# Pinning in Rust: A Complete Guide

**Estimated reading time: ~85 minutes** (or ~5 minutes for the TL;DR below)

This document provides an in-depth exploration of pinning in Rust—why it exists, how it works, and how to use it correctly. We'll cover everything from first principles to advanced patterns like structural pinning, drop guarantees, API design, and how to verify your own pinning code.

## TL;DR

**Five rules:**

1. `Pin<P>` means: *the pointee won't be moved or have its memory invalidated until it is dropped.*
2. It only matters for `!Unpin` types (async blocks, types with `PhantomPinned`). For `T: Unpin`, `Pin<&mut T>` behaves exactly like `&mut T`.
3. Pin with `Box::pin` (heap) or `pin!` (stack). Treat `Pin::new_unchecked` as a last resort: its promise is permanent.
4. In a struct, decide **per field** which handle you hand out. `#[pin]` field: hand out `Pin<&mut Field>` (callers can poll it) but **never** `&mut Field` (a `&mut` lets safe code `mem::swap` it away). Non-pinned field: hand out `&mut Field` (free to move) but never `Pin<&mut Field>`. Let `pin-project` write the projection.
5. `Drop` runs in place. Never move a structurally pinned field out in `Drop::drop`.

**Cheat sheet:**

| Operation | `T: Unpin` | `T: !Unpin` |
|-----------|-----------|-------------|
| `Pin::new(&mut t)` | ✓ | ✗ use `Box::pin`, `pin!`, or `unsafe` |
| `Pin<&mut T>` → `&mut T` | ✓ `get_mut()` / `DerefMut` | `unsafe` `get_unchecked_mut()` only |
| `mem::swap` / `replace` / `take` through the pin | ✓ | ✗ unsound (can't be written in safe code) |
| `pin.set(new)` | ✓ | ✓ old value is dropped in place |
| Read through `&T` (`Deref`) | ✓ | ✓ |
| Move the value *before* it is pinned | ✓ | ✓ |
| Move the value *after* it is pinned | ✓ | ✗ never, even after the `Pin` is gone |
| `(&mut fut).await` | ✓ | ✗ pin it first with `pin!` / `Box::pin` |

## Table of Contents

1. [The Problem: Self-Referential Types](#the-problem-self-referential-types)
2. [What Pin Actually Does](#what-pin-actually-does)
3. [The Unpin Trait](#the-unpin-trait)
4. [Creating Pinned Values](#creating-pinned-values)
5. [Why Box::pin?](#why-boxpin)
6. [Stack Pinning](#stack-pinning)
7. [Structural Pinning](#structural-pinning)
8. [Pin Drop Guarantees](#pin-drop-guarantees)
9. [The pin-project Crate](#the-pin-project-crate)
10. [Essential Pin Methods and Macros](#essential-pin-methods-and-macros)
11. [Common Patterns and Pitfalls](#common-patterns-and-pitfalls)
12. [Pin in Async Rust](#pin-in-async-rust)
13. [Pin Beyond Async](#pin-beyond-async)
14. [Verifying Pin Code](#verifying-pin-code)
15. [Exercises](#exercises)
16. [Version Notes](#version-notes)
17. [Summary](#summary)

---

## The Problem: Self-Referential Types

### Why Can't Rust Have Self-References?

In most languages, creating a struct that points to itself is straightforward:

```c
// C code - works fine
struct Node {
    int value;
    struct Node* self_ptr;  // Can point to this very struct
};
```

In Rust, this is problematic. Consider:

```rust
struct SelfReferential {
    data: String,
    ptr: *const String,  // Supposed to point to `data`
}

impl SelfReferential {
    fn new(data: String) -> Self {
        let mut s = SelfReferential {
            data,
            ptr: std::ptr::null(),
        };
        s.ptr = &s.data;  // Point to our own field
        s
    }
}
```

**The problem**: When this function returns, `s` is moved to the caller's stack frame. But `ptr` still points to where `data` *used to be*. Now `ptr` is a dangling pointer—undefined behavior.

```
Before return:                After return (MOVE):
┌──────────────────┐          ┌──────────────────┐
│ Stack frame of   │          │ Stack frame of   │
│ new()            │          │ caller           │
├──────────────────┤          ├──────────────────┤
│ data: "hello"    │◄─┐       │ data: "hello"    │ (moved here)
│ ptr: ────────────┼──┘       │ ptr: ────────────┼──► ??? (dangling!)
└──────────────────┘          └──────────────────┘
```

### Where Do Self-References Come From?

You might think "I'll just avoid self-referential structs." But they appear implicitly through async/await. Here's a concrete example:

```rust
async fn example() {
    let data = [1, 2, 3];          
    let slice = &data[..];         // <── THIS is the self-reference!
    some_async_op().await;         //     `slice` is a pointer INTO `data`
    println!("{:?}", slice);       //     Both must be stored in the future
}
```

> **Why an array and not a `Vec`?** A `Vec`'s elements live in a separate heap allocation, so a pointer into them stays valid even when the `Vec` itself is moved. A self-reference is only dangerous when it points at data stored *inline* in the struct, like the array above (or a reference to the local variable itself).

**What actually happens:**

1. **The async fn returns immediately** - it doesn't run the body, it returns a `Future`
2. **The future is a struct** - containing all local variables that live across `.await` points
3. **The future gets moved** - from the call site to wherever it's stored (heap, executor, etc.)

The compiler transforms the async fn into a state machine struct:

```rust
// This struct IS the future. Both `data` AND `slice` live INSIDE it.
enum ExampleFuture {
    // ─── State 0: Before any code runs ───
    Start,
    
    // ─── State 1: After first .await, before println ───
    AfterAwait { 
        data: [i32; 3],       // `data` is a FIELD of this struct
        slice: *const [i32],  // `slice` POINTS TO `data` above! 
                              //  ↑ THIS IS THE SELF-REFERENCE
    },
    
    // ─── State 2: Future completed ───
    Done,
}
```

**The problem:**

```rust
let fut = example();        // Future created on stack (State: Start)
                            // `data` and `slice` don't exist yet

let boxed = Box::new(fut);  // MOVED to heap at address 0x1000
                            // Still safe - no self-references yet

// Executor polls, future runs until .await:
// 1. Transitions to AfterAwait state  
// 2. `data` initialized at address 0x1000 + offset
// 3. `slice` set to point at 0x1000 + offset (pointing into `data`)
//    
//    Memory layout:
//    ┌─────────────────────────────────┐
//    │ AfterAwait @ 0x1000             │
//    │   data: [1, 2, 3]  @ 0x1008     │ ◄─┐
//    │   slice: 0x1008 ───────────────────┘ (points to data)
//    └─────────────────────────────────┘

// If we moved the future NOW:
let moved = *boxed;         // Future moves to stack at 0x2000
                            //
//    Memory layout AFTER move:
//    ┌─────────────────────────────────┐
//    │ AfterAwait @ 0x2000             │
//    │   data: [1, 2, 3]  @ 0x2008     │   (data moved here)
//    │   slice: 0x1008 ─────────────────► DANGLING! Points to old location!
//    └─────────────────────────────────┘
```

`slice` still contains `0x1008` but `data` now lives at `0x2008`. Using `slice` is undefined behavior.

### The Core Insight

Rust's move semantics are incompatible with self-references. The solution isn't to prevent self-references (they're too useful), but to **prevent moves after self-references are established**.

That's what `Pin` does.

---

## What Pin Actually Does

### The Pin Type

`Pin<P>` is a wrapper around a pointer type `P` (like `&mut T`, `Box<T>`, `Rc<T>`):

```rust
pub struct Pin<P> {
    pointer: P,
}
```

The key is what `Pin` **doesn't** let you do: get a `&mut T` that would allow moving the `T` (via `mem::swap`, `mem::replace`, or plain assignment—all of which copy the bytes to a new location).

### The Invariant

`Pin<P>` where `P: Deref<Target = T>` guarantees:

> The value `T` will not be moved from its current memory location for the rest of its lifetime (until drop).

This is enforced through the API:

```rust
impl<P: Deref> Pin<P> {
    // Can always get a shared reference (can't move through &T)
    pub fn as_ref(&self) -> Pin<&P::Target> { ... }
}

// (Simplified: these live on `Pin<&'a mut T>`)
impl<'a, T: ?Sized> Pin<&'a mut T> {
    // Getting &mut is ONLY allowed if T: Unpin
    pub fn get_mut(self) -> &'a mut T
    where
        T: Unpin,
    { ... }
    
    // Otherwise, you need unsafe
    pub unsafe fn get_unchecked_mut(self) -> &'a mut T { ... }
}
```

**Why `as_ref` returning `Pin<&T>` matters:**

You use `Pin<&T>` to call methods that require pinned receivers.

**Key fact: `Pin<P>` implements `Deref` when `P` implements `Deref`:**

```rust
// From the standard library:
impl<P: Deref> Deref for Pin<P> {
    type Target = P::Target;
    
    fn deref(&self) -> &Self::Target {
        &*self.pointer  // Just delegates to the inner pointer
    }
}

// This means:
// - Pin<&T>     implements Deref<Target = T>
// - Pin<Box<T>> implements Deref<Target = T>  
// - Pin<&mut T> implements Deref<Target = T>
```

So inside a method with `self: Pin<&Self>`, you access fields normally:

```rust
struct MyFuture {
    completed: bool,
}

impl MyFuture {
    fn is_complete(self: Pin<&Self>) -> bool {
        // self is Pin<&MyFuture>, but Deref lets us use it like &MyFuture:
        self.completed  // Works because Pin<&Self>: Deref<Target = Self>
    }
    
    // Equivalent explicit version:
    fn is_complete_explicit(self: Pin<&Self>) -> bool {
        let this: &Self = &*self;  // Deref coercion
        this.completed
    }
}

// Usage:
let future: Pin<Box<MyFuture>> = Box::pin(MyFuture::new());
let is_done = future.as_ref().is_complete();
```

Without `as_ref`, you couldn't call these methods on a `Pin<Box<T>>` because the receiver type wouldn't match.

### Pinning Is a Property of the Value, Not of the `Pin`

This is the single most misunderstood point, so it's worth stating plainly:

> **Once a `!Unpin` value has been pinned, it stays pinned forever.** The promise outlives the `Pin<&mut T>` that created it.

```rust
let mut fut = make_self_referential_future();
{
    // SAFETY: this promise is PERMANENT, not scoped to the block below
    let pinned = unsafe { Pin::new_unchecked(&mut fut) };
    let _ = pinned.poll(&mut cx);
} // `pinned` is gone here, but `fut` is STILL pinned

let moved = fut; // ✗ UNSOUND: the pin contract outlives the Pin wrapper
```

The borrow checker only knows the `&mut` borrow ended; it has no idea that `fut` made a promise. That's why `Pin::new_unchecked` is `unsafe`. By calling it you promise **all** of the following:

1. The pointee will not be moved or otherwise invalidated, **for the rest of its life**, until its destructor has run. This holds even after the `Pin` is dropped.
2. The pointer type's `Deref`/`DerefMut` impls don't move out of the pointee and always return the same pinned location. Ordinary pointers (`&mut T`, `Box<T>`, `Rc<T>`, `Arc<T>`) satisfy this; a hostile custom pointer might not.
3. The pointee's memory won't be freed or reused without `Drop::drop` running first (see [Pin Drop Guarantees](#pin-drop-guarantees)).

This is why `pin!` and `Box::pin` are safe: both make it impossible to name the original value again, so no code can break the promise.

---

### Creating a Pin

```rust
// For Unpin types, you can pin anything (it's a no-op conceptually)
let mut x = 5;
let pinned: Pin<&mut i32> = Pin::new(&mut x);  // OK because i32: Unpin

// For !Unpin types, you need a stable memory location
let future = async { /* ... */ };
// Pin::new(&mut future);  // ERROR: future is not Unpin
let pinned: Pin<Box<_>> = Box::pin(future);  // OK: Box provides stable location
```

---

## The Unpin Trait

### What Unpin Means

`Unpin` is an auto-trait that most types implement. It says:

> "This type doesn't care about being pinned. Even after pinning, moves are safe."

```rust
// These are all Unpin:
// - All primitives (i32, bool, f64, etc.)
// - References (&T, &mut T)
// - Most standard library types
// - Any struct where all fields are Unpin

struct AllUnpin {
    a: i32,
    b: String,
    c: Vec<u8>,
}
// AllUnpin: Unpin automatically
```

### Opting Out of Unpin

To create a !Unpin type, you need either:

1. **PhantomPinned marker**:
```rust
use std::marker::PhantomPinned;

struct NotUnpin {
    data: String,
    _pin: PhantomPinned,
}
// NotUnpin: !Unpin
```

2. **A !Unpin field** (like most futures):
```rust
async fn foo() {}
// The future returned by foo() is !Unpin
```

### Why Auto-Implement Unpin?

Most types don't have self-references, so pinning them is pointless. Making `Unpin` opt-out means you only pay the complexity cost when you actually need pinning guarantees.

```rust
// For Unpin types, Pin is effectively transparent:
fn takes_pin<T: Unpin>(pinned: Pin<&mut T>) {
    let regular: &mut T = Pin::into_inner(pinned);
    // Can move *regular freely
}
```

---

## Creating Pinned Values

Before discussing `Box::pin`, let's survey all the ways to create pinned values.

### Method 1: `Pin::new()` — Only for Unpin Types

Takes a **pointer** (like `&mut T`, `Box<T>`), not the value itself:

```rust
use std::pin::Pin;

let mut value = String::from("hello");
let pinned: Pin<&mut String> = Pin::new(&mut value);  // &mut value is the pointer

// This works because String: Unpin
// Pin::new requires the pointed-to type to be Unpin
```

**Signature:**
```rust
impl<P: Deref> Pin<P> 
where
    P::Target: Unpin,  // The type BEHIND the pointer must be Unpin
{
    pub fn new(pointer: P) -> Pin<P> { ... }
    //         ^^^^^^^^^ P is a pointer type: &mut T, Box<T>, Rc<T>, etc.
}
```

### Method 2: `Box::pin()` — For Any Type

```rust
use std::pin::Pin;

let future = async { 42 };  // !Unpin
let pinned: Pin<Box<_>> = Box::pin(future);

// Works for any type, Unpin or not
// The Box provides a stable heap location
```

### Method 3: `pin!()` Macro — Stack Pinning

```rust
use std::pin::pin;

let future = async { 42 };
let pinned: Pin<&mut _> = pin!(future);  // Pinned on the stack

// Or with tokio:
tokio::pin!(my_future);
```

The macro expands to something like:
```rust
let pinned = unsafe { Pin::new_unchecked(&mut { future }) };
// `future` is moved into a hidden temporary that is only reachable through
// `pinned`, so it can't be moved again afterwards.
```

`pin!` only takes an expression, and the pinned value lives until the end of the enclosing statement or block (the temporary's lifetime rules apply). `tokio::pin!` is the older equivalent that takes an identifier and shadows it.

### Method 4: `Pin::new_unchecked()` — Unsafe, Manual

```rust
use std::pin::Pin;

let mut value = MyNotUnpinType::new();
// SAFETY: We promise not to move `value` after this
let pinned = unsafe { Pin::new_unchecked(&mut value) };
```

**When to use:** Almost never directly. Use `pin!()` macro instead.

### Summary Table

| Method | Works with !Unpin? | Allocation | Safety |
|--------|-------------------|------------|--------|
| `Pin::new()` | No (Unpin only) | None | Safe |
| `Box::pin()` | Yes | Heap | Safe |
| `pin!()` macro | Yes | Stack | Safe |
| `Pin::new_unchecked()` | Yes | None | Unsafe |

---

## Why Box::pin?

### The Stability Problem

`Pin` guarantees a value won't move, but where does the value live?

```rust
fn bad_attempt() {
    let mut future = async { /* ... */ };
    let pinned = unsafe { Pin::new_unchecked(&mut future) };
    // Now `pinned` promises `future` won't move...
    
    // ...but `future` is on the stack and will be destroyed when
    // this function returns! The promise is meaningless.
}
```

For pinning to be useful, the value needs a **stable memory location**:
- The heap (via `Box`, `Rc`, `Arc`)
- A carefully managed stack location

### Box Provides Heap Stability

`Box::pin` is the standard solution:

```rust
pub fn pin(x: T) -> Pin<Box<T>> {
    // 1. Allocate x on the heap
    // 2. Return a Pin wrapper
    // The heap location is stable for the lifetime of the Box
}
```

```rust
let future = async { /* ... */ };
let pinned: Pin<Box<dyn Future<...>>> = Box::pin(future);

// The future is now on the heap. Even if we move `pinned`,
// the Box's pointer remains valid—the actual future doesn't move.
```

### The Indirection

```
Stack                    Heap
┌─────────────┐         ┌─────────────────────┐
│ pinned:     │         │                     │
│ Pin<Box<T>> │────────►│  T (the future)     │
│             │         │  (never moves)      │
└─────────────┘         └─────────────────────┘
```

Moving `pinned` on the stack is fine because the `Box` pointer is just a member of the stack-allocated `pinned` variable—the heap pointer gets copied. The actual value `T` itself stays put.

### When Box::pin Is Used

1. **Type erasure**: `Pin<Box<dyn Future>>` for trait objects
2. **Returning futures**: Can't return references to stack locals
3. **Storing futures**: In collections or struct fields
4. **Any time you need a stable, owned, pinned value**

### The Cost

`Box::pin` has costs:
- Heap allocation
- Pointer indirection
- Potential cache misses

For hot paths, consider stack pinning or custom futures.

---

## Stack Pinning

### The Concept

Stack pinning pins a value to its current stack location. It's more efficient than `Box::pin` but requires care.

### The tokio::pin! Macro

```rust
use tokio::pin;

async fn example() {
    let future = some_async_fn();
    pin!(future);  // future is now Pin<&mut impl Future>
    
    // Can use pinned future
    future.await;
}
```

The macro expands to something like:

```rust
let future = some_async_fn();
// Shadow `future` with a pinned reference
let mut future = future;
#[allow(unused_mut)]
let mut future = unsafe { Pin::new_unchecked(&mut future) };
```

### Why This Is Safe

The macro creates a situation where:
1. The original variable is shadowed immediately
2. Only the pinned reference is accessible
3. The original can't be moved because it can't be named

### Manual Stack Pinning (Unsafe)

```rust
fn manual_stack_pin() {
    let mut future = some_async_fn();
    
    // SAFETY: We guarantee not to move `future` after this point
    let pinned = unsafe { Pin::new_unchecked(&mut future) };
    
    // Use pinned...
    
    // CRITICAL: Don't do anything with `future` directly anymore!
    // std::mem::swap(&mut future, &mut other);  // UNDEFINED BEHAVIOR
}
```

### Stack Pinning Pitfalls

```rust
fn bad_stack_pin() -> impl Future<Output = ()> {
    let future = async { /* ... */ };
    
    // WRONG: Can't return a reference to a local!
    // let pinned = unsafe { Pin::new_unchecked(&mut future) };
    // pinned  // Dangling reference
    
    // This is why Box::pin exists for returning futures
    Box::pin(future)
}
```

---

## Structural Pinning

**The situation:** you own a struct, and someone holds a `Pin<&mut YourStruct>`. They call one of your methods and you want to give them access to one of its fields. **What kind of reference do you hand back?**

That question *is* structural pinning. First, the three kinds of reference you could return, and what each one lets the receiver do:

1. **`&Field`**: read-only. Always safe to hand out.
2. **`Pin<&mut Field>`**: the receiver can mutate the field and call methods that need a pinned receiver (like `poll`), but has **no safe way to move it**.
3. **`&mut Field`**: the receiver can do **anything**, including moving the field out with `mem::swap`, `mem::replace` or `mem::take`.

For each field, you choose one of two contracts. It's one or the other, never both:

| | **Structurally pinned** field | **Not structurally pinned** field |
|---|---|---|
| Meaning | Pinning the struct **also pins this field's value**: it must stay put until it's dropped | Pinning the struct only fixes **where the field sits**. Its *value* can still be swapped, `take()`n or replaced |
| `pin-project` syntax | `#[pin] inner: F` | `count: u32` |
| You hand out | `Pin<&mut Field>` | `&mut Field` |
| Callers **can** | Poll it, call pinned methods | Mutate it, move it, `take()` it |
| Callers **can't** | Move it | Poll it (polling needs a `Pin`) |
| You **must never** | Hand out `&mut Field`, or move it yourself | Hand out `Pin<&mut Field>` |
| Typical fields | Nested futures, self-referential data | Counters, flags, config, a closure in an `Option` you `take()` |

(`&Field` is fine in both columns.)

The "must never" row is the heart of it, and the next section explains why.

**Pin projection** is the act of going from `Pin<&mut Struct>` to the handles above, one per field: `Pin<&mut Field>` for the structurally pinned ones, and `&mut Field` for the others. It's called "projection" because the pin guarantee is projected from the struct down onto individual fields.

### The Key Insight: `&mut` Is a Permission to Move

Why is `&mut Field` forbidden for a structurally pinned field? Because in Rust, **holding a `&mut T` means you can move the `T` out, in 100% safe code**:

```rust
let r: &mut T = /* any &mut T */;
let old = std::mem::replace(r, new_value);  // moves the old T out: safe
let old = std::mem::take(r);                // safe (if T: Default)
std::mem::swap(r, &mut other);              // safe
```

There's no way for a type to forbid that: `mem::swap` works on *every* `&mut T`, including `!Unpin` ones. The **only** protection `Pin` offers is that it doesn't hand you the `&mut T` in the first place. So structural pinning is really a promise about which references you give out. Break it with one careless method:

```rust
struct Wrapper<F> {
    inner: F,   // we treat this as structurally pinned: we poll it in place
}

impl<F> Wrapper<F> {
    // ✗ Hands out &mut to a structurally pinned field.
    // The `unsafe` here is the only place the promise is checked, and it is wrong.
    fn inner_mut(self: Pin<&mut Self>) -> &mut F {
        unsafe { &mut self.get_unchecked_mut().inner }
    }
}

// A caller in COMPLETELY SAFE code can now move the pinned value:
fn evil<F: Default>(w: Pin<&mut Wrapper<F>>) -> F {
    let r: &mut F = w.inner_mut();
    std::mem::take(r)   // `F` is moved out of a pinned struct. No `unsafe` needed.
}
```

Notice where the blame lies: `evil` contains no `unsafe` and is perfectly legal Rust. The unsoundness is entirely in `inner_mut`, the one method that handed out the `&mut`. That's why `unsafe` pin code must be audited from the *provider's* side: every `&mut` you hand out is a permission slip for the receiver to move that field.

Now contrast with `Pin<&mut Field>`, the handle you *should* hand out for a pinned field. It has no safe way to move the value, so the compiler stops the same attack:

```rust
#[pin_project]
struct S<F> {
    #[pin] fut: F,      // structurally pinned  -> project() gives Pin<&mut F>
    count: u32,         // not pinned           -> project() gives &mut u32
    name: String,       // not pinned           -> project() gives &mut String
}

fn demo<F: Future + Default>(s: Pin<&mut S<F>>) {
    let this = s.project();

    *this.count += 1;                         // ✓ &mut u32: free to mutate
    let old = std::mem::take(this.name);      // ✓ &mut String: free to MOVE
    let p: Pin<&mut F> = this.fut;            // ✓ can poll it...

    // std::mem::take(this.fut);              // ✗ E0308: expected `&mut _`, found `Pin<&mut F>`
    // let r: &mut F = this.fut;              // ✗ E0308: no way to turn Pin<&mut F> into &mut F
}
```

And the mirror image: a field that is *not* `#[pin]` can be moved around freely, but can't be polled, because polling needs `Pin<&mut F>` and you only have `&mut F`:

```rust
#[pin_project]
struct S<F> {
    fut: F,             // forgot #[pin]
}
// this.fut.poll(cx);   // ✗ E0599: no method named `poll` found for `&mut F`
```

**Two questions this raises:**

- *"Why not make every field `Pin<&mut Field>`, to be safe?"* Because then you could never move or `take()` anything, and plain data (`count: u32`) would need `Pin` ceremony for no benefit. Moving data in and out of a struct is normal, useful Rust; you only give that up for fields that need it.
- *"Why not hand out `&mut` for everything?"* Because then nothing could be polled in place, and self-referential futures could be moved by any caller.

**And what about `&mut Struct` (the whole struct)?** For a `!Unpin` struct, safe code can't get a `&mut Struct` out of a `Pin<&mut Struct>`, so plain `&mut self` methods are only callable *before* the struct is pinned, when moving is still fine. (The one exception is `Drop::drop`, which always gets `&mut self`; see [Step 3 below](#how-to-reason-about-structural-pinning-in-practice).)

> **If you just want working code:** Use the `pin-project` crate. Mark fields with `#[pin]` when you need `Pin<&mut Field>` (typically nested futures you need to poll), then call `.project()`. The crate generates all the unsafe projection code and makes the bad handouts above compile errors. The rest of this section explains *why* these rules exist.

### The Problem

You have a pinned struct. How do you access its fields?

```rust
struct MyFuture {
    inner: SomeOtherFuture,
    state: u32,
}

impl Future for MyFuture {
    type Output = ();
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // self is Pin<&mut MyFuture>
        // We need Pin<&mut SomeOtherFuture> to poll inner
        // How do we get it?
    }
}
```

### What Is Structural Pinning?

First, let's understand how fields are stored in memory:

**Fields are stored inline (embedded), not as pointers:**

```rust
struct SomeFuture {
    data: [i32; 3],
    ptr: *const i32,  // Self-reference: points to data[0]
}

struct MyStruct {
    future: SomeFuture,  // SomeFuture's bytes are stored HERE, inline
}
```

```
MyStruct in memory at address 0x1000:
┌─────────────────────────────────────────┐
│ future: SomeFuture                      │
│   ├─ data: [1, 2, 3]     @ 0x1000       │ ◄─┐
│   └─ ptr: 0x1000 ────────────────────────────┘ (points to data)
└─────────────────────────────────────────┘
```

When you pin `MyStruct`, the **memory addresses are fixed**—the struct won't move, so its fields won't move. That's guaranteed.

**But you can still move a VALUE out of a field:**

A Rust "move" copies the bytes to a new location. Even with a pinned struct, `option.take()` can copy the bytes out:

```rust
struct MyStruct {
    future: Option<SomeFuture>,
}

let pinned: Pin<&mut MyStruct> = ...;

// This is STILL possible with unsafe:
unsafe {
    let inner = pinned.get_unchecked_mut();
    // get_unchecked_mut() gives us &mut MyStruct, bypassing Pin.
    // Now we can call take() which needs &mut Option<SomeFuture>.
    // This MOVES the SomeFuture bytes out of the Option!
    let stolen = inner.future.take();  // Copies bytes to `stolen`!
}
// If `future` is meant to be structurally pinned, the above is UNSOUND.
// If `future` is NOT structurally pinned, this is fine.
```

```
BEFORE take():                          
┌─────────────────────────┐
│ Option::Some @ 0x1000   │
│   SomeFuture            │
│     data: [1,2,3]       │ ◄─┐ at 0x1008
│     ptr: 0x1008 ───────────┘ points here ✓
└─────────────────────────┘

AFTER take() — bytes copied to `stolen`:
┌─────────────────────────┐     ┌─────────────────────────┐
│ Option::None @ 0x1000   │     │ stolen @ 0x2000         │
│   (empty)               │     │   SomeFuture            │
└─────────────────────────┘     │     data: [1,2,3]       │   at 0x2008
                                │     ptr: 0x1008 ────────┼──► DANGLING!
                                └─────────────────────────┘
```

The bytes were copied, but `ptr` still contains `0x1008`. The data is now at `0x2008`. **The self-reference is broken.**

**Putting the memory picture together:** handing out `Pin<&mut Field>` is only safe if we promise to NEVER move the value out of that field, *and* to never hand out a `&mut Field` that would let someone else do it ([see above](#the-key-insight-mut-is-a-permission-to-move)). Here's the shape of that promise in code:

```rust
struct Wrapper<F> {
    inner: F,  // F is a self-referential future
}

impl<F: Future> Wrapper<F> {
    fn get_inner(self: Pin<&mut Self>) -> Pin<&mut F> {
        // QUESTION: Is this safe?
        unsafe { self.map_unchecked_mut(|w| &mut w.inner) }
    }
}
```

If `inner` is "structurally pinned", the above is safe—we promise never to move the value out of `inner`.

> **⚠️ This is a hard guarantee YOU must uphold—the compiler cannot check it.**
> 
> The `unsafe` block is where you assert: "I, the programmer, guarantee this field will never be moved out." If you later add a method that moves the field, you've introduced undefined behavior. The compiler won't stop you.
>
> Note: The **wrapper struct itself** can be moved freely before it's pinned. A `Wrapper<F>` can be passed between functions, stored in collections, even sent between threads/executors—all fine. The guarantee only kicks in **after** someone creates a `Pin<&mut Wrapper<F>>`. From that point on, the structurally pinned field must not be moved.

### Example: How a Moving Method Breaks Pinning

Here's another concrete example. A common pattern is wanting to "swap out" a contained future:

```rust
struct Resettable<F> {
    future: F,
}

impl<F> Resettable<F> {
    // Pin projection: gives caller Pin<&mut F>
    fn project(self: Pin<&mut Self>) -> Pin<&mut F> {
        // SAFETY: `future` is structurally pinned, so we must never move it
        unsafe { self.map_unchecked_mut(|r| &mut r.future) }
    }
    
    // Looks innocent—who doesn't want to swap out their task?
    // But it takes Pin<&mut Self>, so it can be called on a pinned value.
    fn replace_future(self: Pin<&mut Self>, new_future: F) -> F {
        unsafe { std::mem::replace(&mut self.get_unchecked_mut().future, new_future) }
    }
}
```

**Having both methods is unsound.** Here's the disaster scenario:

```rust
// Create a self-referential future
let self_ref = async {
    let data = [1, 2, 3];
    let slice = &data[..];      // Self-reference!
    some_async_op().await;
    println!("{:?}", slice);
};

let mut resettable = Box::pin(Resettable { future: self_ref });

// Poll the inner future until it suspends at `.await`.
// Now `slice` points into the future's own memory.
let _ = resettable.as_mut().project().poll(cx);

// ✗ The future is MOVED out of the pinned struct into `old`...
let old = resettable.as_mut().replace_future(async { 42 });

// ...and `old` is a self-referential future at a new address,
// whose `slice` still points at the old one. Polling it is UB:
// old.await;
```

We promised (via `project`) that `future` would stay put, then moved it. The compiler can't see the contradiction because both methods are individually legal.

**The fix:** Pick one: either provide a projection and never move the field, or allow moving and never hand out `Pin<&mut F>`.

```rust
impl<F> Resettable<F> {
    // Option A: keep the projection, drop replace_future().
    fn project(self: Pin<&mut Self>) -> Pin<&mut F> { /* ... */ }

    // Option B: keep replace_future(), but only hand out &mut F (the field
    // is then NOT structurally pinned, so it can never be polled in place).
    fn future_mut(&mut self) -> &mut F { &mut self.future }
}
```

> **What about overwriting instead of moving?** *Assigning* a whole new value, as in `self.set(new)` on a `Pin<&mut T>`, is fine. The old value is dropped **in place** (not moved), and the new value hasn't been pinned yet, so no pinning invariant is violated. The unsound operations are the ones that move the *old* value out: `mem::replace`, `mem::swap`, `mem::take`, `Option::take`.

### Projection in Practice

"Projecting" a pin means turning `Pin<&mut Struct>` into one handle per field. Here is the whole mental model in four steps:

1. **You have** `Pin<&mut MyStruct>`: the whole struct is pinned and can't move.
2. **You want** a handle to a field. For a nested future, that has to be `Pin<&mut Field>`, because `Future::poll` takes `self: Pin<&mut Self>`.
3. **You call** `.project()`, which returns a struct with one handle per field: `Pin<&mut Field>` for structurally pinned fields, `&mut Field` for the others.
4. **The safety contract:** for every field exposed as `Pin<&mut Field>`, you promise to **never** move that field's value out, and to **never** hand out a `&mut` to it.

Written by hand, a projection looks like this. Look at the two lines inside the struct literal: they are where the per-field decision is made.

```rust
impl MyStruct {
    fn project(self: Pin<&mut Self>) -> ProjectedMyStruct<'_> {
        // SAFETY: we promise `pinned_field` is never moved, and we never expose
        // a `&mut` to it. `not_pinned_field` is treated as ordinary data.
        unsafe {
            let this = self.get_unchecked_mut();
            ProjectedMyStruct {
                pinned_field: Pin::new_unchecked(&mut this.pinned_field),  // structurally pinned
                not_pinned_field: &mut this.not_pinned_field,              // not pinned
            }
        }
    }
}

struct ProjectedMyStruct<'a> {
    pinned_field: Pin<&'a mut SomeType>,      // Pinned handle: can poll, can't move
    not_pinned_field: &'a mut OtherType,      // Plain handle: can move, can't poll
}
```

With `pin-project`, you write only the per-field decision (`#[pin]` or not), and the macro generates the code above:

```rust
use pin_project::pin_project;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

#[pin_project]                              // Generates project() and the projection struct
struct RetryFuture<F> {
    #[pin]  inner: F,                       // Will project to Pin<&mut F>
            attempts: u32,                  // Will project to &mut u32
}

impl<F: Future> Future for RetryFuture<F> {
    type Output = F::Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<F::Output> {
        let this = self.project();          // Project: Pin<&mut Self> → one handle per field
        //  this.inner:    Pin<&mut F>      — can pass to F::poll()
        //  this.attempts: &mut u32         — can modify directly

        *this.attempts += 1;
        this.inner.poll(cx)                 // F::poll() needs Pin<&mut F> ✓
    }
}
```

**Why can't we just use `&mut F` to poll?** Because `Future::poll` requires `Pin<&mut Self>`. A future may contain self-references (e.g., an async block borrowing a local variable across an `.await`). If you could get `&mut F`, you could `mem::swap` it to a different location, breaking those self-references. `Pin<&mut F>` prevents that.

### When Should a Field Be Structurally Pinned?

**Structurally pin a field when you need `Pin<&mut Field>` from `Pin<&mut Struct>`.**

The most common case: **nested futures that you need to poll**.

```rust
#[pin_project]
struct MyFuture<F> {
    // STRUCTURALLY PINNED: We need Pin<&mut F> to call inner.poll()
    #[pin]
    inner: F,
}

impl<F: Future> Future for MyFuture<F> {
    type Output = F::Output;
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<F::Output> {
        // We MUST get Pin<&mut F> because Future::poll requires it
        let inner: Pin<&mut F> = self.project().inner;  // Pin projection
        inner.poll(cx)
    }
}
```

**Requirements for structural pinning:**

1. **No `repr(packed)`**: Packed structs can silently move fields during access
2. **Don't move/swap/take the field**, anywhere. That includes `Drop::drop`
3. **Never hand out `&mut Field`**, since a `&mut` lets the receiver do the moving for you
4. **If you implement `Drop`**: Don't move the field out in your drop impl
5. **The struct must not be `Unpin` unless every structurally pinned field is `Unpin`.** The automatic `Unpin` impl already guarantees this, so just don't override it

### When Should a Field NOT Be Structurally Pinned?

**Don't structurally pin a field if you need to move, swap, replace, or take it, or if callers need a plain `&mut Field`.**

#### Example 1: Option<T> where you call `.take()`

```rust
#[pin_project]
struct Map<F, G> {
    #[pin]
    future: F,
    // NOT PINNED: We never poll this, and we need to .take() it when the future completes
    f: Option<G>,
}

impl<F: Future, G: FnOnce(F::Output) -> T, T> Future for Map<F, G> {
    type Output = T;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<T> {
        let this = self.project();
        let output = ready!(this.future.poll(cx));  // `future` is pinned: needed for poll
        let f = this.f.take().expect("polled after completion");  // `f` is not: take() is fine
        Poll::Ready(f(output))
    }
}
```

If `f` were `#[pin]`, `.take()` would be **unsound**—you'd be moving a pinned value. Only fields you never need pinned (here, a closure that's called by value rather than polled) can be moved freely.

> **What if the field you want to "take" is a *future*?** A future has to be pinned to be polled, so it can't be an unpinned field. Keep it `#[pin]` and clear it **in place** instead of moving it out: `this.future.set(None)` (`Pin<&mut Option<F>>::set` drops the old value where it is), and poll it via `this.future.as_pin_mut()`.

#### Example 2: Swappable/replaceable fields

```rust
#[pin_project]
struct Timeout<F> {
    // NOT PINNED: We want to replace the deadline when reset
    deadline: Instant,
    
    // PINNED: We poll this, never replace it
    #[pin]
    inner: F,
}

impl<F> Timeout<F> {
    fn reset(self: Pin<&mut Self>, new_deadline: Instant) {
        let this = self.project();
        *this.deadline = new_deadline;  // OK: deadline is not pinned, `&mut Instant`
        // Can't replace this.inner—it's pinned, we only have Pin<&mut F>
    }
}
```

#### Example 3: Fields you need mutable access to without Pin

```rust
#[pin_project]
struct Counter {
    // NOT PINNED: Simple data, no reason to complicate access
    count: usize,
    
    // PINNED: Contains self-references
    #[pin]
    async_state: AsyncStateMachine,
}

impl Counter {
    fn increment(self: Pin<&mut Self>) {
        let this = self.project();
        *this.count += 1;  // Regular &mut usize, not Pin<&mut usize>
    }
}
```

### Decision Summary

| You need to... | Structurally pin? | What you hand out |
|----------------|-------------------|-------------------|
| Poll a nested `Future` | ✓ Yes | `Pin<&mut Field>` |
| The field has self-references | ✓ Yes | `Pin<&mut Field>` |
| Call `.take()` on `Option<T>` | ✗ No | `&mut Field` |
| Swap or replace the field | ✗ No | `&mut Field` |
| It's simple data (`usize`, `bool`) | ✗ No | `&mut Field` |
| The field is always `Unpin` | ✗ No (pointless) | `&mut Field` |

> **If you're unsure:** pinning a field you didn't need to is not *unsafe* with `pin-project` (the macro enforces the promise for you), but it isn't free either. A `#[pin]` field can never be moved (`take`, `replace`, `swap` are gone; you can only clear it in place with `set`), it makes your struct `!Unpin` whenever that field is (adding `T: Unpin` bounds for generic fields, which callers will feel), it forces you to use `#[pinned_drop]` instead of a plain `Drop`, and a pinned `count: u32` becomes an awkward `Pin<&mut u32>`. Under-pinning is cheap to fix: forget `#[pin]` on a future and you get `E0599: no method named poll found for &mut F`. So: **pin the fields you poll or that depend on their address, and leave the rest plain.** If you're writing the projection by hand with `unsafe`, be stricter: every pinned field is a promise the compiler won't check, so pin only what you must.

Now that you know which handle each field gets, the next section is the audit: how to check that your code really keeps the promise.

### How to Reason About Structural Pinning in Practice

Since the compiler can't check this, **you** must audit your code. Here's how:

**Step 1: Audit every `&mut` and `Pin<&mut>` you hand out**

Remember the [key insight](#the-key-insight-mut-is-a-permission-to-move): every `&mut Field` you give a caller is a permission slip to move that field. So for a structurally pinned field, go through your whole impl block and make a ledger of **everything you hand out**:

- `Pin<&mut Field>` or `&Field`: ✓ fine
- `&mut Field` (directly, or wrapped in something like `Option<&mut Field>` or an iterator): ✗ never
- Any `get_unchecked_mut()` call: look at what happens to the `&mut` it returns. It must be used only to project to *other* fields, or to write non-moving updates, never to move the pinned field.

A `&mut Self` method (the *whole* struct) is only a problem if it can be called on a *pinned* value. For a `!Unpin` type, safe code can't turn a `Pin<&mut Self>` into `&mut Self`, so plain `&mut self` methods are only reachable before pinning, which is fine. So the methods to audit are the ones with a `self: Pin<&mut Self>` receiver:
```rust
impl<F> Wrapper<F> {
    // ✗ DANGEROUS: Hands out &mut to the pinned field from a pinned receiver
    fn get_inner_mut(self: Pin<&mut Self>) -> &mut F {
        unsafe { &mut self.get_unchecked_mut().inner }
    }
    
    // ✗ DANGEROUS: Moves the pinned field out
    fn steal(self: Pin<&mut Self>) -> F where F: Default {
        unsafe { std::mem::take(&mut self.get_unchecked_mut().inner) }
    }
    
    // ✓ SAFE: Pin<&mut Self> receiver, returns Pin<&mut F>
    fn project(self: Pin<&mut Self>) -> Pin<&mut F> { ... }
    
    // ✓ SAFE: Only shared access
    fn inspect(&self) -> &F { &self.inner }
}
```

**Step 2: Search for these dangerous operations on the field**

If any of these can happen to your pinned field, it's NOT structurally pinned:

```rust
// ALL of these MOVE the OLD value out:
std::mem::swap(&mut self.inner, &mut other);  // ✗ Swap
std::mem::replace(&mut self.inner, new);       // ✗ Replace
std::mem::take(&mut self.inner);               // ✗ Take
let moved = self.inner;                        // ✗ Move out
option_field.take();                           // ✗ Option::take moves inner

// This one is fine: the old value is dropped in place (same as Pin::set)
self.inner = new_value;                        // ✓ Assignment
```

**Step 3: Check your Drop implementation**

**The danger:** `Drop::drop` receives `&mut self`, NOT `Pin<&mut Self>`. This is a backdoor that bypasses all your careful pinning work. Even if every other method takes `Pin<&mut Self>`, Rust will call `drop(&mut self)` when the value is destroyed.

```rust
impl<F> Drop for Wrapper<F> {
    fn drop(&mut self) {
        // HERE'S THE DANGER:
        // - All your methods carefully took Pin<&mut Self>
        // - But Drop::drop gives you &mut Self anyway!
        // - You now have &mut access to the "pinned" field
        
        let _ = std::mem::take(&mut self.inner);  // ✗ COMPILES! But UNSOUND
    }
}
```

**Why is this unsound?** Pin's "drop guarantee" promises TWO things:

1. The value won't move until drop
2. **Drop WILL be called** while the value is still at its pinned location

That second part is crucial. A self-referential type's `Drop` implementation might need to clean up those self-references safely. It expects to run while the data is still in place:

```rust
impl Drop for SelfReferential {
    fn drop(&mut self) {
        // I expect my self-references to still be valid here!
        // I might need to de-register a callback, unlink from a list, etc.
        // If someone moved me before my drop ran, these references are garbage.
    }
}
```

If your `Wrapper::drop` calls `std::mem::take(&mut self.inner)`, you:
1. Move `inner` to a temporary location
2. The temporary is dropped immediately (at the new location!)
3. `inner`'s drop runs with broken self-references → **undefined behavior**

**To be clear:** Implementing `Drop` is fine—just don't move the pinned field:

```rust
impl<F> Drop for Wrapper<F> {
    fn drop(&mut self) {
        // ✓ OK: Read from the pinned field
        println!("dropping wrapper with state: {:?}", self.inner.some_field);
        
        // ✓ OK: Modify non-pinned fields
        self.counter = 0;
        
        // ✓ OK: Call methods that need a pinned receiver, via an explicit Pin
        // SAFETY: `inner` is never moved here, and it is dropped in place afterwards
        unsafe { Pin::new_unchecked(&mut self.inner) }.cleanup();
        
        // ✗ DANGEROUS: Move/swap/take the pinned field
        // let _ = std::mem::take(&mut self.inner);
    }
}
```

> **Careful with plain `&mut self` methods on the field.** Calling `self.inner.cleanup()` where `cleanup(&mut self)` is fine only if that method itself never moves `*self` (e.g. via `mem::swap(self, ..)`). Safe code is allowed to do that to any `&mut T`, even for `!Unpin` types, so prefer methods taking `Pin<&mut Self>` and construct the `Pin` as shown above. This is also the idiom the standard library docs recommend: put the real logic in a function taking `Pin<&mut Self>`, and have `Drop::drop` call it with `Pin::new_unchecked(self)`.

**What if you know there are no pinning invariants to break?** Then moving is fine:

```rust
impl<F> Drop for Wrapper<F> {
    fn drop(&mut self) {
        // If you can GUARANTEE that `inner` has nothing that depends on its
        // address at this point (no self-references, no registered pointers
        // held elsewhere, e.g. the future completed, or F: Unpin), then
        // moving it is safe:
        
        // SAFETY: `inner` is address-independent because [your reason here]
        let _ = std::mem::take(&mut self.inner);  // OK if guarantee holds
    }
}
```

The key question is: **does `inner` (or its `Drop` impl) depend on its own address staying the same?** If yes, don't move it. If no, you're fine.

For extra safety, use `#[pinned_drop]` from `pin-project` which gives you `Pin<&mut Self>` instead of `&mut self`, making it harder to accidentally move pinned fields.

**Step 4: Make sure the type isn't `Unpin` by accident**

Structural pinning only means something if the struct is `!Unpin` whenever a structurally pinned field is `!Unpin`. The automatic `Unpin` impl gives you exactly that. The danger is overriding it:

```rust
// ✗ UNSOUND: claims Wrapper is Unpin even when F isn't.
// Safe code can now do Pin::new(&mut wrapper).get_mut() and swap `inner` out.
unsafe impl<F> Unpin for Wrapper<F> {}
```

Only implement `Unpin` manually with a bound like `where F: Unpin` for every structurally pinned field. `pin-project` rejects any other manual `Unpin` impl.

**Checklist for a structurally pinned field:**

- [ ] No `Pin<&mut Self>` method hands out `&mut Field` (only `Pin<&mut Field>`)
- [ ] No `Pin<&mut Self>` method moves/swaps/takes the field (`Pin::set`/assignment is fine)
- [ ] `Drop` impl (if any) doesn't move the field
- [ ] The struct is `Unpin` only if the field is `Unpin`
- [ ] The struct is not `#[repr(packed)]`
- [ ] Or: use `pin-project` crate which enforces these at compile time!

**This is why `pin-project` exists:** it generates the projection code AND checks these invariants at compile time, so you don't have to manually audit.

**What happens if you provide a pin projection for a field that ISN'T structurally pinned?** The projection becomes unsound. Consider a variant where `inner` is `Option<F>` and we provide both a projection *and* a way to move the value out:

```rust
struct Wrapper<F> {
    inner: Option<F>,
}

impl<F> Wrapper<F> {
    // Pin projection — promises inner won't move
    fn project_inner(self: Pin<&mut Self>) -> Option<Pin<&mut F>> {
        unsafe {
            self.get_unchecked_mut().inner.as_mut().map(|f| Pin::new_unchecked(f))
        }
    }
    
    // But this method MOVES the value out — breaking the promise!
    fn take_inner(self: Pin<&mut Self>) -> Option<F> {
        unsafe { self.get_unchecked_mut().inner.take() }
    }
}

// The disaster:
let pinned_wrapper: Pin<&mut Wrapper<SelfRefFuture>> = ...;
let inner_pin: Pin<&mut SelfRefFuture> = pinned_wrapper.as_mut().project_inner().unwrap();
// inner_pin PROMISES the future won't move

let stolen = pinned_wrapper.take_inner();  // MOVED! Future copied to new location
// inner_pin now points at None memory — undefined behavior!
```

**The lesson:** You must pick one handle per field. Either hand out `Pin<&mut Field>` (and never move the field or expose a `&mut` to it), or allow moving (and never hand out `Pin<&mut Field>`). The table at the [top of this section](#structural-pinning) summarizes the choice.

---

## Pin Drop Guarantees

### The Drop Problem

When a pinned value is dropped, `Drop::drop(&mut self)` is called. This gives you `&mut self`—enough to move fields!

```rust
impl Drop for SelfReferential {
    fn drop(&mut self) {
        // self is &mut SelfReferential
        // We can do std::mem::swap(&mut self.data, &mut other)
        // This would move data... violating pinning?
    }
}
```

### The Pin Drop Guarantee

`Pin` makes a crucial guarantee:

> A pinned value will not be moved from its memory location until it is dropped. **Drop will be called while the value is still in place.**

This means:
- During `drop()`, the value is still at its pinned location
- The value's `Drop` impl can rely on self-references still being valid
- After `drop()` returns, the memory may be deallocated

**Subtlety:** The pin contract for a `Pin<&mut Wrapper>` ends when `Wrapper::drop` starts. But if `Wrapper` has a structurally pinned field `F`, that field's *own* pin contract persists until `F::drop` runs. So you still shouldn't move `F` out in `Wrapper::drop`—doing so would call `F::drop` at the wrong location.

**Bad code example:**

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;

/// Registers its own address with some external system once pinned,
/// and unregisters that address in its own `Drop`.
struct Registered {
    id: u32,
    _pin: PhantomPinned, // !Unpin: address must stay stable once registered
}

impl Registered {
    fn register(self: Pin<&mut Self>) {
        let addr = &*self as *const Self;
        external::register(addr); // external system now holds a raw pointer to `self`
    }
}

impl Drop for Registered {
    fn drop(&mut self) {
        // Relies on `self` still being at the address that was registered.
        external::unregister(self as *const Self);
    }
}

// `Wrapper` structurally pins `inner`: it only ever hands out Pin<&mut Registered>.
struct Wrapper {
    inner: Registered,
}

impl Wrapper {
    fn inner(self: Pin<&mut Self>) -> Pin<&mut Registered> {
        // SAFETY: structural pinning; `inner` is never moved out of `Wrapper`
        unsafe { self.map_unchecked_mut(|w| &mut w.inner) }
    }
}

impl Drop for Wrapper {
    fn drop(&mut self) {
        // ✗ UNSOUND: `Wrapper`'s own pin contract is over, but `inner`'s is not.
        // This moves `inner` to a temporary on the stack...
        let old = std::mem::replace(&mut self.inner, Registered { id: 0, _pin: PhantomPinned });
        // ...and `old` is dropped at the end of this scope, at a NEW address.
        // `Registered::drop` calls `unregister(<new address>)`, but the external
        // system still holds the OLD address. It now has a dangling pointer.
    }
}
```

What went wrong:
1. `inner` was registered while pinned at address `A` (inside `Wrapper`).
2. `Wrapper::drop` ran. Its pin contract has ended, so this *looks* like free rein, but `inner` is a separate pinned value whose contract only ends when `Registered::drop` runs *at address `A`*.
3. `mem::replace` moved `inner` to address `B`, so `Registered::drop` ran at `B` and unregistered the wrong address.
4. The external system still holds `A`, which is freed once `Wrapper` is deallocated → use-after-free.

The fix is simply not to move `inner` in `Wrapper::drop`. Do nothing with it and the compiler-generated drop glue will drop `inner` in place, right after `Wrapper::drop` returns:

```rust
impl Drop for Wrapper {
    fn drop(&mut self) {
        // ✓ Don't touch `inner` by value. Drop glue runs `Registered::drop`
        // on it in place, at address `A`.
    }
}
```

### Safe Drop for Pinned Types

For most cases, the default Drop is fine. But sometimes you need to control *when* a structurally pinned field is dropped (e.g. before other cleanup in the same `Drop`), while still dropping it in place. Wrapping it in `ManuallyDrop` lets you do that:

```rust
struct HasPinnedField {
    pinned: ManuallyDrop<SomeNonUnpin>,
    _pin: PhantomPinned,
}

impl Drop for HasPinnedField {
    fn drop(&mut self) {
        // SAFETY: `pinned` is dropped in place (never moved), and this is the
        // only place it is dropped, because `ManuallyDrop` suppresses the
        // compiler's automatic drop of the field.
        unsafe {
            ManuallyDrop::drop(&mut self.pinned);
        }
    }
}
```

**Note:** `ManuallyDrop` turns off the automatic drop of the field. Once you wrap a field in it, `SomeNonUnpin::drop` runs *only* if you call `ManuallyDrop::drop` yourself, and it will not run a second time afterwards. This has two consequences:

- If you forget to call it, the field is leaked and its `Drop` never runs.
- If you call it twice (or call it and then use `ManuallyDrop::take`), you get a double drop, which is undefined behavior. After `ManuallyDrop::drop`, the field is a dead value and must not be touched again.

`ManuallyDrop::drop` drops the value in place, so it does not break the pin contract. `ManuallyDrop::take` moves the value out, which does break it. Don't use `take` on a structurally pinned field.

### The PinnedDrop Pattern

**The problem:** Regular `Drop::drop` gives you `&mut self`, which lets you accidentally move pinned fields. You have to manually uphold the pinning invariant.

**The solution:** `pin-project` provides `#[pinned_drop]` which gives you `Pin<&mut Self>` instead:

```rust
use pin_project::{pin_project, pinned_drop};

#[pin_project(PinnedDrop)]
struct MyType {
    #[pin]
    future: SomeFuture,
    data: String,
}

#[pinned_drop]
impl PinnedDrop for MyType {
    fn drop(self: Pin<&mut Self>) {
        // self is Pin<&mut Self>, not &mut Self!
        // Can use project() to access fields safely
        let this = self.project();
        // this.future is Pin<&mut SomeFuture>
        // this.data is &mut String
        
        // Can't accidentally do this (won't compile):
        // std::mem::take(&mut this.future);  // ERROR: this.future is Pin<&mut>
        
        // Do cleanup...
    }
}
```

**Why this is safer:**
- You get `Pin<&mut Self>`, not `&mut self`
- You can call `project()` to get the proper pinned/unpinned field references
- Moving pinned fields is a compile error, not a silent bug
- The API guides you toward correct usage

### Drop Order and Structural Pinning

When a struct with structurally pinned fields is dropped:

1. `Drop::drop()` is called (if impl'd)
2. Fields are dropped in declaration order
3. Each structurally pinned field is dropped while still pinned

```rust
#[pin_project(PinnedDrop)]
struct TwoFutures {
    #[pin]
    first: FutureA,   // Dropped second (field drop order)
    #[pin]
    second: FutureB,  // Dropped third
}

#[pinned_drop]
impl PinnedDrop for TwoFutures {
    fn drop(self: Pin<&mut Self>) {
        // Dropped first — both fields are still in place here
        let this = self.project();
        // this.first: Pin<&mut FutureA> — still pinned, safe to access
        // this.second: Pin<&mut FutureB> — still pinned, safe to access
    }
}
```

> **Note:** `pin-project` rejects `impl Drop` on types with `#[pin]` fields — you must use `#[pinned_drop]` instead, which gives you `Pin<&mut Self>` and makes it a compile error to accidentally move a pinned field.

### Unsafe Drop Interactions

If you implement `Drop` for a type with structurally pinned fields, you must NOT:

```rust
impl Drop for BadDrop {
    fn drop(&mut self) {
        // DON'T: Move a structurally pinned field
        let stolen = std::mem::take(&mut self.pinned_field);  // UNSOUND
        
        // DON'T: Swap a structurally pinned field
        std::mem::swap(&mut self.pinned_field, &mut other);  // UNSOUND
        
        // OK: Read from pinned fields
        println!("{}", self.pinned_field.some_value);
        
        // OK: Call methods that need a pinned receiver via an explicit Pin
        // (a plain `&mut self` method could itself mem::swap the field)
        unsafe { Pin::new_unchecked(&mut self.pinned_field) }.some_method();
    }
}
```

### Why Drop Gets &mut self, Not Pin<&mut Self>

Rust's `Drop` trait predates `Pin` and uses `&mut self`:

```rust
trait Drop {
    fn drop(&mut self);
}
```

This can't be changed without breaking every existing `Drop` impl, so the rules are:
1. `Drop::drop` runs *in place*, at the pinned address, so a pinned type can rely on its address staying stable during `drop`
2. After `Drop::drop` returns, the value's *fields* are dropped in place too (the structurally pinned ones included)
3. So `Drop::drop` must **not** move any structurally pinned field out: its own pin contract on the field lasts until that field's destructor runs

Also note what the guarantee does *not* cover: a pinned value may be **leaked** (`mem::forget`, reference cycles) and then its destructor never runs. What's guaranteed is that its memory isn't freed or reused *without* running the destructor first. This is why unsafe code can use the pinned address (e.g. in an intrusive list) as long as `Drop` removes it before the memory goes away.

For user code in drop that wants to maintain pin invariants during cleanup, `PinnedDrop` exists.

---

## The pin-project Crate

### Why pin-project Exists

Writing correct pin projections manually is error-prone:

```rust
// Manual projection - easy to mess up
unsafe {
    let this = self.get_unchecked_mut();
    Pin::new_unchecked(&mut this.field)
}
```

`pin-project` generates safe, correct projections:

```rust
use pin_project::pin_project;

#[pin_project]
struct MyFuture<F> {
    #[pin]
    inner: F,
    state: u32,
}
```

### How It Works

The macro generates:

```rust
// Generated by #[pin_project]
struct MyFuture<F> {
    inner: F,
    state: u32,
}

// Projection type
struct __MyFutureProjection<'a, F> {
    inner: Pin<&'a mut F>,   // Pinned projection
    state: &'a mut u32,      // Regular reference
}

impl<F> MyFuture<F> {
    fn project(self: Pin<&mut Self>) -> __MyFutureProjection<'_, F> {
        unsafe {
            let this = self.get_unchecked_mut();
            __MyFutureProjection {
                inner: Pin::new_unchecked(&mut this.inner),
                state: &mut this.state,
            }
        }
    }
}
```

### Usage

```rust
use pin_project::pin_project;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

#[pin_project]
struct Timeout<F> {
    #[pin]
    future: F,
    #[pin]
    delay: tokio::time::Sleep,
    cancelled: bool,  // Not pinned
}

impl<F: Future> Future for Timeout<F> {
    type Output = Option<F::Output>;
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        
        // this.future: Pin<&mut F>
        // this.delay: Pin<&mut Sleep>
        // this.cancelled: &mut bool
        
        if *this.cancelled {
            return Poll::Ready(None);
        }
        
        // Poll the inner future
        if let Poll::Ready(value) = this.future.poll(cx) {
            return Poll::Ready(Some(value));
        }
        
        // Check timeout
        if this.delay.poll(cx).is_ready() {
            *this.cancelled = true;
            return Poll::Ready(None);
        }
        
        Poll::Pending
    }
}
```

### pin-project Variants

**`#[pin_project]`** - Standard projection
```rust
#[pin_project]
struct Foo<T> {
    #[pin]
    pinned: T,
    unpinned: u32,
}
```

**`#[pin_project(PinnedDrop)]`** - Custom pinned drop
```rust
#[pin_project(PinnedDrop)]
struct Foo<T> {
    #[pin]
    pinned: T,
}

#[pinned_drop]
impl<T> PinnedDrop for Foo<T> {
    fn drop(self: Pin<&mut Self>) {
        // Custom drop with Pin access
    }
}
```

**`#[pin_project(!Unpin)]`** - Force !Unpin
```rust
#[pin_project(!Unpin)]
struct AlwaysPinned<T> {
    #[pin]
    inner: T,
}
// AlwaysPinned: !Unpin even if T: Unpin
```

**`#[pin_project(project = Name)]`** - Custom projection name
```rust
#[pin_project(project = FooProj)]
struct Foo<T> {
    #[pin]
    inner: T,
}
// Generated type is FooProj instead of __FooProjection
```

### What pin-project Checks

The macro enforces:

1. **No `repr(packed)`**: Compile error if used
2. **Consistent pinning**: A field is either always pinned or never
3. **Safe Drop**: If you implement `Drop`, must use `PinnedDrop`
4. **No `Unpin` impl**: You can't manually impl `Unpin` (would break projections); use `UnsafeUnpin` if you really need to

> **Alternatives:** [`pin-project-lite`](https://docs.rs/pin-project-lite) offers the same `#[pin]` field model as a declarative macro (no proc-macro compile cost), and the standard library's `pin!` and `Pin::set`/`as_pin_mut` cover simple cases without any crate.

---

## Essential Pin Methods and Macros

This section covers the key APIs you'll use constantly when working with Pin.

### The `ready!` Macro

`ready!` is used in `poll` implementations to early-return on `Pending`:

```rust
use std::task::ready;

fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<String> {
    let this = self.project();

    // Without ready!:
    let value = match this.inner_future.as_mut().poll(cx) {
        Poll::Ready(v) => v,
        Poll::Pending => return Poll::Pending,
    };
    
    // With ready! (equivalent):
    let value = ready!(this.inner_future.as_mut().poll(cx));
    
    // Continue with value...
    Poll::Ready(format!("Got: {}", value))
}
```

**Key points:**
- `ready!(expr)` returns the value if `Ready`, or returns `Pending` from the enclosing function
- It's essentially `expr?` but for `Poll` instead of `Result`
- Available as `std::task::ready!` (Rust 1.64+) or `futures::ready!`

### `Pin::set()` — Replacing a Pinned Value

`set()` replaces the value behind a `Pin<&mut T>` without moving the old value out:

```rust
impl<F: Future> Future for StateMachine<F> {
    type Output = F::Output;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<F::Output> {
        match self.as_mut().project() {
            StateMachineProj::Running { future } => {
                let result = ready!(future.poll(cx));
                // Transition to Done state
                self.set(StateMachine::Done);
                //   ^^^ Drops the old state in place, then writes the new one
                Poll::Ready(result)
            }
            StateMachineProj::Done => panic!("polled after done"),
        }
    }
}
```

**Signature:**
```rust
impl<P: DerefMut> Pin<P> {
    pub fn set(&mut self, value: P::Target)
    where
        P::Target: Sized;
}
```

**Why `set()` and not assignment?**
- `Pin<&mut T>` only implements `DerefMut` when `T: Unpin`, so for `!Unpin` types you can't write `*self = new_value`
- `set()` provides a safe way to replace the entire pinned value
- It drops the old value in-place, then writes the new value
- Safe for state machine transitions where you're replacing the entire enum

### `as_mut()` — Reborrowing a Pin

`as_mut()` is very useful for reborrowing a `Pin<&mut T>` so you can use it multiple times:

```rust
fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
    // First use
    let result = self.as_mut().project().future.poll(cx);
    //               ^^^^^^^^ reborrow - self is still usable
    
    if result.is_pending() {
        // Second use - would fail without as_mut() above
        *self.as_mut().project().counter += 1;
    }
    
    // Can still use self
    self.as_mut().project().future.poll(cx)
}
```

**Without `as_mut()`:**
```rust
// This won't compile:
let proj1 = self.project();  // self is moved
let proj2 = self.project();  // ERROR: self was moved
```

**Signature:**
```rust
impl<P: DerefMut> Pin<P> {
    pub fn as_mut(&mut self) -> Pin<&mut P::Target>;
}
```

### `as_ref()` — Downgrading to Shared Pin

`as_ref()` converts `Pin<&mut T>` to `Pin<&T>` (or `Pin<Box<T>>` to `Pin<&T>`):

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
    // Get a shared pinned reference
    let shared: Pin<&Self> = self.as_ref();
    
    // Call methods that only need Pin<&Self>
    if shared.is_complete() {
        return Poll::Ready(());
    }
    
    // ...
}

// Useful for calling methods on Pin<Box<T>>:
let boxed: Pin<Box<MyFuture>> = Box::pin(MyFuture::new());
let pinned_ref: Pin<&MyFuture> = boxed.as_ref();
pinned_ref.some_method();  // Method taking Pin<&Self>
```

### `map_unchecked_mut()` — Manual Pin Projection

For manual projections without `pin-project`:

```rust
impl Wrapper {
    fn project_inner(self: Pin<&mut Self>) -> Pin<&mut Inner> {
        // SAFETY: Inner is structurally pinned
        unsafe { self.map_unchecked_mut(|this| &mut this.inner) }
    }
}
```

**When to use:** Almost never—use `pin-project` instead. But useful for understanding what projection macros generate.

### `poll_fn` — Creating Futures from Closures

`std::future::poll_fn` creates a future from a poll function:

```rust
use std::future::poll_fn;
use std::task::Poll;

async fn example() {
    // Create a future that yields once then completes
    let mut yielded = false;
    let result = poll_fn(|cx| {
        //         ^^ Where does cx come from?
        if yielded {
            Poll::Ready(42)
        } else {
            yielded = true;
            cx.waker().wake_by_ref();  // Schedule re-poll
            Poll::Pending
        }
    }).await;  // ← The .await is key!
    
    println!("Got: {}", result);  // "Got: 42"
}
```

**How does the closure get `cx`?**

1. `poll_fn(|cx| ...)` returns a `Future`, it doesn't run the closure yet
2. When you `.await` it, the async runtime (tokio, async-std, etc.) polls the future
3. The runtime provides the `Context` containing the waker
4. That `Context` is passed to your closure each time it's polled

```rust
// poll_fn is roughly equivalent to:
struct PollFn<F>(F);

impl<F, T> Future for PollFn<F>
where
    F: FnMut(&mut Context<'_>) -> Poll<T> + Unpin,  // Unpin keeps this example free of `unsafe`
{
    type Output = T;
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<T> {
        // The runtime provides cx, we pass it to your closure
        (self.get_mut().0)(cx)
    }
}
```

**Practical example — wrapping a blocking check:**

```rust
use std::future::poll_fn;
use std::task::Poll;

async fn wait_for_file(path: &str) {
    poll_fn(|cx| {
        if std::path::Path::new(path).exists() {
            Poll::Ready(())
        } else {
            // Schedule a wake-up (in real code, use a proper watcher)
            let waker = cx.waker().clone();
            std::thread::spawn(move || {
                std::thread::sleep(std::time::Duration::from_millis(100));
                waker.wake();
            });
            Poll::Pending
        }
    }).await;
}
```

**Useful for:**
- Testing poll behavior
- Wrapping non-async APIs
- One-off futures without defining a struct

### The Rest of the Pin API

A tour of the smaller methods you'll meet in real code. (The snippets in this section were compiled and run, including under Miri.)

```rust
use std::pin::Pin;
use std::rc::Rc;
use std::sync::Arc;

// as_pin_mut: Pin<&mut Option<T>> -> Option<Pin<&mut T>>
// The idiomatic way to poll an Option<Future> that you also want to clear.
let mut slot: Pin<Box<Option<MyFuture>>> = Box::pin(Some(MyFuture::new()));
if let Some(fut) = slot.as_mut().as_pin_mut() {
    // fut: Pin<&mut MyFuture>, safe to poll
}
slot.set(None);  // drops the old future IN PLACE; never moves it

// Rc::pin / Arc::pin: shared-ownership pinning
let rc: Pin<Rc<u32>> = Rc::pin(1);
let arc: Pin<Arc<u32>> = Arc::pin(2);

// get_ref: Pin<&T> -> &T with the original lifetime (Deref only gives a shorter one)
let r: &u32 = Pin::get_ref(Pin::new(&5u32));

// into_inner: unwrap the pointer, ONLY for Unpin pointees
let inner: &u32 = Pin::into_inner(Pin::new(&5u32));

// as_deref_mut: Pin<&mut Pin<Box<T>>> -> Pin<&mut T>
let mut boxed: Pin<Box<u32>> = Box::pin(3);
let m: Pin<&mut u32> = Pin::as_deref_mut(Pin::new(&mut boxed));

// map_unchecked / map_unchecked_mut: manual projection (unsafe: YOU promise structural pinning)
let projected: Pin<&u32> = unsafe { Pin::new(&pair).map_unchecked(|p| &p.a) };

// Pin<&mut dyn Future>: pinned trait objects work without Box
let mut f = Box::pin(async { 7 });
let dyn_fut: Pin<&mut dyn Future<Output = i32>> = f.as_mut();
```

| Method | Needs `Unpin`? | Notes |
|--------|---------------|-------|
| `Pin::new` / `get_mut` / `into_inner` | Yes | Safe; basically unwrap/wrap |
| `Pin::get_ref` / `as_ref` | No | Shared access is always safe |
| `Pin::set` | No | Drops the old value in place |
| `as_pin_mut` (on `Pin<&mut Option<T>>`) | No | Pinned `Option` field pattern |
| `as_deref_mut` | No | Flattens `Pin<&mut Pin<P>>` |
| `Rc::pin` / `Arc::pin` / `Box::pin` | No | Allocate and pin in one step |
| `new_unchecked` / `get_unchecked_mut` / `map_unchecked(_mut)` / `into_inner_unchecked` | No | `unsafe`: you uphold the contract |

### Quick Reference Table

| Method/Macro | Purpose | Common Usage |
|--------------|---------|--------------|
| `ready!(expr)` | Early return on Pending | Inside `poll()` implementations |
| `self.set(val)` | Replace pinned value | State machine transitions |
| `self.as_mut()` | Reborrow Pin<&mut T> | Multiple uses in one poll |
| `self.as_ref()` | Pin<&mut T> → Pin<&T> | Calling shared methods |
| `pin!()` | Stack pinning | Local futures |
| `Box::pin()` | Heap pinning | Owned/returned futures |
| `project()` | Pin projection | Accessing pinned fields |
| `poll_fn()` | Closure → Future | Ad-hoc futures |

---

## Common Patterns and Pitfalls

### Pattern: Implementing Future

```rust
use pin_project::pin_project;

#[pin_project]
pub struct Map<F, G> {
    #[pin]
    future: F,
    f: Option<G>,  // NOT pinned - we need to take() it
}

impl<F: Future, G: FnOnce(F::Output) -> T, T> Future for Map<F, G> {
    type Output = T;
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<T> {
        let this = self.project();
        
        match this.future.poll(cx) {
            Poll::Ready(output) => {
                let f = this.f.take().expect("polled after completion");
                Poll::Ready(f(output))
            }
            Poll::Pending => Poll::Pending,
        }
    }
}
```

**Note**: `f` is NOT pinned because we need `take()`.

### Pattern: State Machines

```rust
#[pin_project(project = StateProj)]
enum State<A, B> {
    First {
        #[pin]
        future: A,
    },
    Second {
        #[pin]
        future: B,
    },
    Done,
}

impl<A: Future, B: Future<Output = A::Output>> Future for State<A, B> {
    type Output = A::Output;
    
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        match self.as_mut().project() {
            StateProj::First { future } => {
                let value = ready!(future.poll(cx));
                self.set(State::Done);
                Poll::Ready(value)
            }
            StateProj::Second { future } => {
                let value = ready!(future.poll(cx));
                self.set(State::Done);
                Poll::Ready(value)
            }
            StateProj::Done => panic!("polled after completion"),
        }
    }
}
```

### Pitfall: Needless Double Pinning

```rust
// UNNECESSARY: Pin<Box<_>> is already pinned (and is always Unpin itself)
#[pin_project]
struct Wrapper {
    #[pin]
    inner: Pin<Box<dyn Future<Output = ()>>>,
}
// project().inner is Pin<&mut Pin<Box<..>>>, so you must call `.as_mut()` on it
// to get the Pin<&mut dyn Future> you actually want to poll.

// BETTER: Leave it unpinned and poll through the box
#[pin_project]
struct Wrapper {
    inner: Pin<Box<dyn Future<Output = ()>>>,
}
// project().inner is &mut Pin<Box<..>>; `this.inner.as_mut().poll(cx)` works directly.
```

### Pitfall: Forgetting #[pin]

```rust
#[pin_project]
struct MyFuture<F> {
    inner: F,  // FORGOT #[pin]!
}

impl<F: Future> Future for MyFuture<F> {
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<...> {
        let this = self.project();
        // this.inner is &mut F, not Pin<&mut F>
        this.inner.poll(cx)  // ERROR: expected Pin<&mut F>
    }
}
```

### Pitfall: Moving Pinned Fields

```rust
#[pin_project]
struct Bad<F> {
    #[pin]
    future: F,
}

impl<F> Bad<F> {
    fn steal(self: Pin<&mut Self>) -> F {
        let this = self.project();
        // this.future is Pin<&mut F>
        
        // Can't do this - won't compile:
        // *this.future  // Can't move out of Pin
        
        // Can't do this either:
        // std::mem::replace(...)  // No &mut F access
        
        unreachable!()
    }
}
```

### Pitfall: Impl Unpin Incorrectly

```rust
#[pin_project]
struct MyType<T> {
    #[pin]
    inner: T,
}

// WRONG: pin-project will error if you try this
// unsafe impl<T> Unpin for MyType<T> {}

// CORRECT: Let pin-project handle Unpin
// MyType<T>: Unpin iff T: Unpin (automatic)
```

### Common Compiler Errors, Decoded

Every row below was reproduced with a minimal program.

| You wrote | Error | What it means / fix |
|-----------|-------|--------------------|
| `Pin::new(&mut not_unpin)` | `E0277: PhantomPinned cannot be unpinned` | `Pin::new` is only for `Unpin` types. Use `Box::pin(x)` or `pin!(x)`. |
| `pinned.get_mut()` on a `!Unpin` type | `E0277: ... cannot be unpinned` | Same cause: safe `&mut` access needs `Unpin`. Use `project()` to reach fields, or `unsafe get_unchecked_mut` only if you uphold the contract. |
| `pinned.field = x` / `mem::swap(&mut *pinned, ..)` | `E0594` / `E0596: cannot assign to / borrow data in dereference of Pin<&mut T>` ... `trait DerefMut is required ... but it is not implemented for Pin<&mut T>` | `DerefMut` is only implemented when `T: Unpin`. Replace the whole value with `pinned.set(..)`, or project to an unpinned field. |
| `fut.poll(cx)` on a plain `impl Future` | `E0599: no method named poll found` | `poll` takes `self: Pin<&mut Self>`. Pin first: `pin!(fut).as_mut().poll(cx)`. |
| `this.inner.poll(cx)` after `project()` | `E0599: no method named poll found for &mut F` | You forgot `#[pin]` on `inner`, so it projected to `&mut F` instead of `Pin<&mut F>`. |
| `let f: Box<dyn Future<Output = ()>>; f.await` | `E0277: dyn Future<Output = ()> cannot be unpinned` | `Box<T>` is only a `Future` when `T: Unpin`. Use `Pin<Box<dyn Future<..>>>` (`Box::pin`) instead. |
| `(&mut fut).await` / `select!` with `&mut fut` | `E0277: {async block} cannot be unpinned` | `&mut F` is a `Future` only if `F: Unpin`. Pin it first (`tokio::pin!(fut)` / `pin!`), then pass `&mut fut`. |
| `unsafe impl Unpin for MyType<T>` with `#[pin_project]` | `E0119: conflicting implementations of trait Unpin` | `pin-project` owns the `Unpin` impl. Use `UnsafeUnpin` if you must customize it. |

---

## Pin in Async Rust

### Why Futures Need Pin

The `Future` trait requires `Pin<&mut Self>`:

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

This is because:
1. Futures are state machines generated by async/await
2. These state machines may contain self-references
3. Polling must not move the future

### The async/await Transformation

```rust
async fn fetch_data(url: &str) -> Data {
    let response = http::get(url).await;
    let text = response.text().await;
    parse(text)
}
```

Becomes conceptually:

```rust
enum FetchDataFuture<'a> {
    Start { url: &'a str },
    WaitingForResponse { 
        url: &'a str,
        get_future: HttpGetFuture,
    },
    WaitingForText {
        response: HttpResponse,
        text_future: TextFuture,
    },
    Done,
}

impl Future for FetchDataFuture<'_> {
    // poll() implementation that transitions between states
}
```

If `text_future` holds a reference to `response` (within the same enum), moving the enum would invalidate that reference.

### Using Pin with Futures

```rust
// Spawning a future (requires stable location)
tokio::spawn(async { ... });  // Internally boxes the future

// Selecting between futures: select! polls them in place without moving them
tokio::select! {
    result = future1 => { ... }
    result = future2 => { ... }
}

// Manual polling
use std::future::Future;
use std::pin::Pin;

fn poll_future(future: Pin<&mut impl Future>) {
    let waker = /* ... */;
    let mut cx = Context::from_waker(&waker);
    let _ = future.poll(&mut cx);
}
```

### Boxing vs Stack Pinning in Async

**Box::pin when:**
- Returning futures from functions
- Storing in collections
- Type erasure needed (`dyn Future`)
- Lifetime/ownership complexities

```rust
fn make_future() -> Pin<Box<dyn Future<Output = i32> + Send>> {
    Box::pin(async { 42 })
}
```

**Stack pinning when:**
- Local future usage
- Performance critical
- Short-lived futures

```rust
async fn local_use() {
    let future = async { 42 };
    tokio::pin!(future);
    // Use pinned future locally
}
```

### The select! Macro and Pinning

`tokio::select!` evaluates each branch *expression* and polls the resulting futures in place, so you don't need to pin futures you hand it by value. If you pass `&mut future`, the future must already be pinned (or `Unpin`), because `&mut F` is only a `Future` when `F: Unpin`:

```rust
let future1 = async { 1 };
let future2 = async { 2 };
tokio::pin!(future1, future2);  // required to use `&mut future1` below

tokio::select! {
    biased;  // Poll branches in order, instead of in random order
    
    result = &mut future1 => {
        // future1 completed
    }
    result = &mut future2 => {
        // future2 completed
    }
}
```

`select!` is typically used in a loop with `&mut future` precisely so the same pinned future can be polled again after another branch wins.

### Putting It All Together: A Mini Executor

Everything so far in ~50 lines: a `block_on`, a hand-written leaf future, a `pin-project` wrapper, and a self-referential `async` block.

```rust
use pin_project::pin_project;
use std::future::Future;
use std::pin::{Pin, pin};
use std::sync::Arc;
use std::task::{Context, Poll, Wake, Waker, ready};
use std::thread::{self, Thread};

// 1. A waker that unparks the thread running block_on.
struct ThreadWaker(Thread);
impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) {
        self.0.unpark();
    }
}

// 2. The executor: pin the future on the stack, then poll it in a loop.
fn block_on<F: Future>(fut: F) -> F::Output {
    let mut fut = pin!(fut); // stack-pinned: no allocation, and `fut` can't be named again
    let waker = Waker::from(Arc::new(ThreadWaker(thread::current())));
    let mut cx = Context::from_waker(&waker);
    loop {
        match fut.as_mut().poll(&mut cx) {  // as_mut(): reborrow so we can poll again
            Poll::Ready(v) => return v,
            Poll::Pending => thread::park(), // sleep until wake() is called
        }
    }
}

// 3. A leaf future: Pending once, then Ready. It is Unpin, so `self.0 = true`
//    works directly through Pin<&mut Self> (DerefMut is available).
struct YieldNow(bool);
impl Future for YieldNow {
    type Output = ();
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if self.0 {
            Poll::Ready(())
        } else {
            self.0 = true;
            cx.waker().wake_by_ref(); // ask to be polled again
            Poll::Pending
        }
    }
}

// 4. A combinator: counts how many times its inner future was polled.
#[pin_project]
struct CountPolls<F> {
    #[pin]
    inner: F,       // structurally pinned: we poll it
    polls: u32,     // plain data: freely mutable
}
impl<F: Future> Future for CountPolls<F> {
    type Output = (F::Output, u32);
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        *this.polls += 1;
        let out = ready!(this.inner.poll(cx));
        Poll::Ready((out, *this.polls))
    }
}

fn main() {
    let fut = CountPolls {
        inner: async {
            let data = [1, 2, 3];
            let slice = &data[..];  // self-reference, stored inside the future
            YieldNow(false).await;  // suspends: the future is polled again later
            slice.iter().sum::<i32>()
        },
        polls: 0,
    };
    assert_eq!(block_on(fut), (6, 2)); // result 6, polled twice
}
```

Trace it: `block_on` pins `CountPolls` once; the first `poll` runs the `async` block up to `YieldNow(false).await`, which returns `Pending` and calls `wake_by_ref`; `park` returns immediately because of the pending unpark; the second `poll` resumes *the same memory* where `slice` still correctly points at `data`.

### Cancellation and Drop Safety

In async Rust, **dropping a future is how you cancel it**. This is where the pin drop guarantee earns its keep:

- Dropping a pinned future at an `.await` runs the destructors of every local that's alive at that point, **in place**.
- Code after the `.await` never runs.
- So any cleanup that must happen on cancellation has to live in a `Drop` impl, not after an `.await`.

```rust
struct Guard(Rc<Cell<bool>>);
impl Drop for Guard {
    fn drop(&mut self) {
        self.0.set(true);
    }
}

let dropped = Rc::new(Cell::new(false));
let d = dropped.clone();
let mut fut = Box::pin(async move {
    let _guard = Guard(d);
    YieldNow(false).await;        // suspended here when the future is dropped
    unreachable!("never resumed");
});

assert!(fut.as_mut().poll(&mut cx).is_pending());
assert!(!dropped.get());
drop(fut);                        // cancellation
assert!(dropped.get());           // Guard::drop ran, at the future's pinned address
```

This is the same mechanism that makes intrusive structures sound (e.g. a future that registers a waiter node in a list *must* unlink it in `Drop`; see [Intrusive Data Structures](#intrusive-data-structures)).

> **Cancellation safety** is a separate, higher-level question: if a future is dropped at *every* possible `.await`, is your program state still consistent? `tokio::select!` drops the losing branches, so futures used there should be cancel-safe (or be polled by `&mut` so they aren't dropped).

### Pin in API Design

**Take `Pin<&mut Self>` only when the implementor may be self-referential.** For everything else, take `&mut self`.

**Poll-style traits** (`Future`, `Stream`, `AsyncRead`, `AsyncWrite`) use `self: Pin<&mut Self>`, and wrappers project the pin through to their inner value:

```rust
trait PollRead {
    fn poll_read(self: Pin<&mut Self>, cx: &mut Context<'_>, buf: &mut [u8])
        -> Poll<std::io::Result<usize>>;
}

#[pin_project]
struct Take<R> {
    #[pin]
    inner: R,
    left: usize,
}

impl<R: PollRead> PollRead for Take<R> {
    fn poll_read(self: Pin<&mut Self>, cx: &mut Context<'_>, buf: &mut [u8])
        -> Poll<std::io::Result<usize>>
    {
        let this = self.project();
        if *this.left == 0 {
            return Poll::Ready(Ok(0));
        }
        let max = buf.len().min(*this.left);
        let n = ready!(this.inner.poll_read(cx, &mut buf[..max]))?;
        *this.left -= n;
        Poll::Ready(Ok(n))
    }
}
```

**Ask for `+ Unpin` when you want callers to have it easy.** If your function only needs to poll a future in place, `Unpin` lets you skip pinning entirely, but it excludes ordinary `async` blocks, so callers must pin them (`pin!`, `Box::pin`) first:

```rust
fn poll_once<F: Future + Unpin>(f: &mut F, cx: &mut Context<'_>) -> Poll<F::Output> {
    Pin::new(f).poll(cx)  // no unsafe, no pin!: `+ Unpin` makes Pin::new available
}
```

**Return `Pin<Box<dyn Future>>` for type erasure**, e.g. in object-safe traits or heterogeneous collections. Remember that `Box<dyn Future>` alone is *not* a `Future` (it isn't `Unpin`):

```rust
type BoxFuture<'a, T> = Pin<Box<dyn Future<Output = T> + Send + 'a>>;
```

**`async fn` in traits** (stable since Rust 1.75) hides the pinning: the returned future is an unnameable associated type, and `await`ing it in generic code just works. It's not object-safe, though, so for `dyn Trait` keep returning `BoxFuture`:

```rust
trait Fetch {
    async fn fetch(&self) -> u32;
}
```

---

## Pin Beyond Async

While `Pin` is most commonly encountered in async Rust, it has several important non-async use cases.

### Intrusive Data Structures

Intrusive collections store pointers directly inside the elements, rather than in separate nodes. This is common in OS kernels and embedded systems for zero-allocation insertion.

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;
use std::ptr::NonNull;

/// A node in an intrusive doubly-linked list.
/// The node contains pointers to siblings—moving it would break the list!
struct Node {
    value: i32,
    prev: Option<NonNull<Node>>,
    next: Option<NonNull<Node>>,
    _pin: PhantomPinned,  // Opt out of Unpin
}

impl Node {
    fn new(value: i32) -> Self {
        Node { value, prev: None, next: None, _pin: PhantomPinned }
    }

    /// Link `self` right after `prev`. Both must be pinned!
    fn link_after(self: Pin<&mut Self>, prev: Pin<&mut Self>) {
        // SAFETY: we only write pointers and never move either node.
        // Raw pointers (not overlapping `&mut`s) keep the aliasing rules happy.
        unsafe {
            let this: *mut Node = self.get_unchecked_mut();
            let prev: *mut Node = prev.get_unchecked_mut();
            (*this).prev = NonNull::new(prev);
            (*this).next = (*prev).next;
            (*prev).next = NonNull::new(this);
            if let Some(next) = (*this).next {
                (*next.as_ptr()).prev = NonNull::new(this);
            }
        }
    }

    fn next_value(&self) -> Option<i32> {
        // SAFETY: linked nodes are pinned and unlink themselves on drop.
        self.next.map(|n| unsafe { n.as_ref().value })
    }
}

impl Drop for Node {
    fn drop(&mut self) {
        // The pin drop guarantee is what makes this sound: we run while still
        // at the address our neighbours point to, and before the memory is freed.
        // SAFETY: neighbours are alive (they unlink themselves before dying).
        unsafe {
            if let Some(prev) = self.prev {
                (*prev.as_ptr()).next = self.next;
            }
            if let Some(next) = self.next {
                (*next.as_ptr()).prev = self.prev;
            }
        }
    }
}

fn main() {
    let mut a = Box::pin(Node::new(1));
    let mut b = Box::pin(Node::new(2));
    let mut c = Box::pin(Node::new(3));
    b.as_mut().link_after(a.as_mut());  // a -> b
    c.as_mut().link_after(b.as_mut());  // a -> b -> c
    assert_eq!(a.next_value(), Some(2));
    drop(b);                            // b unlinks itself: a -> c
    assert_eq!(a.next_value(), Some(3));
}
```

**Why Pin?** If any node moves, the `prev`/`next` pointers in neighboring nodes become dangling. Pinning ensures nodes stay put once linked.

**Why the `Drop` impl matters:** the pin *drop guarantee* is what makes this pattern sound. A linked node's `Drop` unlinks it from its neighbors; otherwise the list is left pointing at freed memory. Because `Drop` is guaranteed to run before a pinned value's memory is reused, neighbors never see a dangling pointer.

**What a violation looks like:** the following moves a linked node out of its pinned `Box`, breaking the contract. The program may happily print a value (silent UB), but Miri catches it; see [Verifying Pin Code](#verifying-pin-code).

```rust
let mut a = Box::pin(Node::new(1));
let mut d = Box::pin(Node::new(4));
d.as_mut().link_after(a.as_mut());   // a -> d
// ✗ Moves the pinned node out of its Box (freeing the Box):
let moved: Node = unsafe { *Pin::into_inner_unchecked(d) };
println!("{:?}", a.next_value());    // `a.next` still points at the freed Box
```

**Real-world examples:**
- Linux kernel's `list_head` pattern (and the Rust-for-Linux `pin-init` machinery)
- `tokio::sync` primitives such as `Notify` and `Semaphore` keep waiters in intrusive lists
- The `futures-intrusive` crate

### FFI and C Interop

When passing Rust data to C code that stores pointers, you must ensure the data doesn't move:

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;

#[repr(C)]
struct CallbackData {
    value: i32,
    // C library stores a pointer to this struct
    _pin: PhantomPinned,
}

extern "C" {
    // C function that stores a pointer to our data
    fn register_callback(data: *mut CallbackData);
    fn unregister_callback(data: *mut CallbackData);
}

impl CallbackData {
    fn new(value: i32) -> Self {
        CallbackData { value, _pin: PhantomPinned }
    }
    
    /// Register with C library. Self must be pinned because C stores our address.
    fn register(self: Pin<&mut Self>) {
        unsafe {
            register_callback(self.get_unchecked_mut());
        }
    }
    
    /// Unregister. Still need Pin because we're still "in" the C library's view.
    fn unregister(self: Pin<&mut Self>) {
        unsafe {
            unregister_callback(self.get_unchecked_mut());
        }
    }
}

// Usage:
fn use_callback() {
    let mut data = Box::pin(CallbackData::new(42));
    data.as_mut().register();
    
    // ... do work ...
    // `data` MUST NOT be moved while registered (the Pin<Box<_>> ensures that)

    data.as_mut().unregister();
    // Now safe to drop
}
```

**Better:** also unregister in `Drop`, so forgetting the manual call (or an early return/panic) can't leave C holding a dangling pointer. This is exactly the situation the pin drop guarantee covers: the destructor runs while the value is still at the registered address. Track a `registered: bool` flag so `Drop` only unregisters if needed.

**Common C patterns requiring Pin:**
- Event loops storing pointers to handlers
- Async I/O libraries (io_uring, epoll with user data)
- Plugin systems with callback registration

### Generators and Coroutines

Rust's experimental generators (now called coroutines, nightly-only) are self-referential, just like async blocks. Coroutines that hold borrows across a `yield` must be declared `static` (immovable), which makes them `!Unpin`:

```rust
#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]
use std::ops::{Coroutine, CoroutineState};
use std::pin::pin;

fn main() {
    let coroutine = #[coroutine] static || {
        let x = [1, 2, 3];
        let slice = &x[..];  // Self-reference across yield!
        yield slice.len();
        yield slice[0] as usize;
    };
    
    // Must pin before resuming (Pin::new would not compile: it's !Unpin)
    let mut pinned = pin!(coroutine);
    
    match pinned.as_mut().resume(()) {
        CoroutineState::Yielded(len) => println!("Length: {}", len),
        _ => {}
    }
    match pinned.as_mut().resume(()) {
        CoroutineState::Yielded(first) => println!("First: {}", first),
        _ => {}
    }
}
```

The `Coroutine::resume` method requires `Pin<&mut Self>` for the same reason `Future::poll` does. (This API is unstable and its syntax has changed between nightlies.)

### Self-Referential Configuration

Sometimes you want a struct that holds both data and references into that data, for efficient access:

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;

/// A parsed config that maintains pointers into the original string.
struct ParsedConfig {
    raw: String,
    // These point into `raw` - classic self-reference
    name: *const str,
    values: Vec<*const str>,
    _pin: PhantomPinned,
}

impl ParsedConfig {
    /// Create unparsed config
    fn new(raw: String) -> Self {
        ParsedConfig {
            raw,
            name: std::ptr::null(),
            values: Vec::new(),
            _pin: PhantomPinned,
        }
    }
    
    /// Parse the config. Must be pinned first!
    fn parse(self: Pin<&mut Self>) {
        unsafe {
            let this = self.get_unchecked_mut();
            
            // Parse and store pointers into `raw`
            let mut lines = this.raw.lines();
            if let Some(name_line) = lines.next() {
                this.name = name_line as *const str;
            }
            for line in lines {
                this.values.push(line as *const str);
            }
        }
    }
    
    /// Access parsed name (safe after parse)
    fn name(&self) -> &str {
        unsafe { &*self.name }
    }
}

// Usage:
fn use_config() {
    let config = ParsedConfig::new("MyApp\nvalue1\nvalue2".to_string());
    let mut pinned = Box::pin(config);
    pinned.as_mut().parse();
    
    println!("Name: {}", pinned.name());  // Zero-copy access!
}
```

**Trade-off:** This pattern avoids copying parsed strings, but requires careful handling of pinning. For most cases, just clone the strings—it's simpler and fast enough.

> **Caveat for this exact example:** the pointers target `raw`'s *heap buffer*, which doesn't move when `ParsedConfig` moves, so Pin isn't strictly needed here (the same reason a `Vec` isn't a good self-reference demo above). It becomes essential when the pointee is stored inline, e.g. `raw: [u8; 256]`. Also, `name()` reads a null pointer if called before `parse()`; real code should track that state.

### Building Self-Referential Types Safely

How do you actually *construct* a self-referential value? The self-reference needs the value's final address, which you don't have until it's pinned. So the standard recipe is **two-phase initialization**:

1. **Build** the value with the self-pointer unset. No self-references exist yet, so moving is fine.
2. **Pin** it (`Box::pin` is simplest) and then, through `get_unchecked_mut`, **fill in** the pointer. Only *write* the pointer; never move anything.

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;
use std::ptr::NonNull;

pub struct Parsed {
    raw: [u8; 32],                       // inline buffer: a pointer into it IS self-referential
    len: usize,
    first_word: Option<NonNull<str>>,    // points into `raw`
    _pin: PhantomPinned,
}

impl Parsed {
    /// Returns an already-pinned value: callers can never observe the unset state.
    pub fn new(s: &str) -> Pin<Box<Self>> {
        assert!(s.len() <= 32);
        let mut raw = [0; 32];
        raw[..s.len()].copy_from_slice(s.as_bytes());

        // Phase 1: build (no self-references yet)
        let mut this = Box::pin(Parsed { raw, len: s.len(), first_word: None, _pin: PhantomPinned });

        // Phase 2: it has its final address now; fill in the self-reference.
        // SAFETY: we only write a pointer into the pinned value; nothing is moved.
        let p = unsafe { this.as_mut().get_unchecked_mut() };
        let text = std::str::from_utf8(&p.raw[..p.len]).unwrap();
        let word = NonNull::from(text.split_whitespace().next().unwrap_or(""));
        p.first_word = Some(word);
        this
    }

    pub fn first_word(&self) -> &str {
        // SAFETY: set in `new`, and `self` is pinned so `raw` hasn't moved.
        unsafe { self.first_word.unwrap().as_ref() }
    }
}

let p = Parsed::new("hello world");
let moved = p;                           // moving the Pin<Box<_>> is fine: the Parsed stays put
assert_eq!(moved.first_word(), "hello");
```

Returning `Pin<Box<Self>>` from the constructor is the key design choice: because the only way to get a `Parsed` is already pinned, the invalid "not yet initialized" state is unreachable and the safe `first_word` accessor can't be misused.

**Alternatives when you don't want to write this by hand:**

| Tool | Approach |
|------|----------|
| [`ouroboros`](https://docs.rs/ouroboros), [`self_cell`](https://docs.rs/self_cell), [`yoke`](https://docs.rs/yoke) | Macro/library-generated self-referential structs behind a safe API (typically by heap-allocating the owner, so no `Pin` appears in your API) |
| [`pin-init`](https://docs.rs/pin-init) / `pinned-init` | Initialize pinned values **in place** without ever moving them, even on the stack or in fixed memory (the Rust-for-Linux approach) |
| Indices instead of pointers | Store `usize` offsets into the owned buffer; no `unsafe` and no `Pin` at all |

> **Rule of thumb:** reach for indices or a library first. Hand-rolled two-phase init is for when you *are* the library.

### Memory-Mapped I/O and Fixed Addresses

When hardware or the kernel stores the address of *your struct* (for example a DMA descriptor or a completion-queue entry), that struct must not move. Note that a mapped region itself (from `mmap`) already has a fixed address and needs no `Pin`; `Pin` is for the Rust value whose address was handed out:

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;

/// Represents a memory region that must not move.
struct MappedRegion {
    base: *mut u8,
    len: usize,
    // Registered with hardware/kernel—address is fixed
    _pin: PhantomPinned,
}

impl MappedRegion {
    /// Access the mapped memory. Must be pinned because the mapping 
    /// is tied to this struct's address in some hardware/kernel table.
    fn write(self: Pin<&mut Self>, offset: usize, data: &[u8]) {
        assert!(offset + data.len() <= self.len);
        unsafe {
            let base = self.get_unchecked_mut().base;
            std::ptr::copy_nonoverlapping(data.as_ptr(), base.add(offset), data.len());
        }
    }
}
```

### When NOT to Use Pin for These Cases

Pin isn't always the right tool:

| Situation | Better Alternative |
|-----------|-------------------|
| Simple arena allocation | Use indices instead of pointers |
| Graph structures | Use `petgraph` or index-based graphs |
| Parent-child references | Use `Rc`/`Arc` + `Weak` |
| Cached computations | Use `OnceCell` or `lazy_static` |
| Short-lived references | Just use lifetimes normally |

**Rule of thumb:** Only reach for `Pin` when:
1. You truly need self-references or fixed addresses
2. The data lives long enough that moves are a real concern
3. Simpler patterns (indices, Rc/Weak) don't fit

---

## Verifying Pin Code

Pin bugs are the kind that compile fine, pass tests, and corrupt memory in production. Here's how to catch them before then.

### Run It Under Miri

[Miri](https://github.com/rust-lang/miri) interprets your program and reports undefined behavior: use-after-free, dangling references, and aliasing violations. It's the best tool for `unsafe` pin code.

```text
rustup +nightly component add miri
cargo +nightly miri test            # run your tests under Miri
cargo +nightly miri run             # or a binary
```

Take the intrusive-list violation from [Intrusive Data Structures](#intrusive-data-structures): moving a linked node out of its pinned `Box`. A normal run prints `Some(4)` and appears to work. Under Miri:

```text
error: Undefined Behavior: constructing invalid value of type &Node: encountered a dangling reference (use-after-free)
   --> .../core/src/ptr/non_null.rs:453:18
    |
453 |         unsafe { &*self.as_ptr().cast_const() }
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Undefined Behavior occurred here
    = note: stack backtrace:
            0: std::ptr::NonNull::<Node>::as_ref::<'_>
            1: Node::next_value::{closure#0}
            ...
            4: main
```

The correct version of the same program (nodes unlink themselves in `Drop`) runs clean under Miri.

**What Miri can't catch:** violations that are *logical* rather than memory-unsafe. For example, the `Registered` / `Wrapper::drop` bug from [Pin Drop Guarantees](#pin-drop-guarantees) leaves a stale address in an external registry, but nothing dereferences it, so Miri stays quiet. For those, you need targeted tests (below). For extra aliasing coverage, also try `MIRIFLAGS="-Zmiri-tree-borrows"`.

### Test Your Pinning Invariants

**1. Assert the type is `!Unpin`.** If someone accidentally removes `PhantomPinned`, all your structural-pinning reasoning silently stops mattering. Lock it in at compile time (this is the trick the `static_assertions` crate uses, with no dependency):

```rust
trait AmbiguousIfUnpin<A> { fn some_item() {} }
impl<T: ?Sized> AmbiguousIfUnpin<()> for T {}
impl<T: ?Sized + Unpin> AmbiguousIfUnpin<u8> for T {}

macro_rules! assert_not_unpin {
    ($t:ty) => {
        // Compiles only if `$t: !Unpin`; otherwise both impls apply and inference is ambiguous.
        const _: fn() = || { let _ = <$t as AmbiguousIfUnpin<_>>::some_item; };
    };
}

assert_not_unpin!(MyFuture);   // E0283 "type annotations needed" if MyFuture: Unpin
```

**2. Assert address stability in debug builds.** If your type depends on its address, record it at the moment it first becomes pinned and re-check it on every entry point:

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
    let addr = &*self as *const Self as usize;
    debug_assert!(self.pinned_at.get() == 0 || self.pinned_at.get() == addr, "moved after pinning!");
    self.pinned_at.set(addr);
    // ...
}
```

**3. Test cancellation at every suspension point.** Poll a future *n* times, drop it, and assert your drop counters/registries are clean. Repeat for every `n` from 0 up to completion. This exercises the `Drop`-in-place guarantee on every path.

**4. Test the leak path.** Pin invariants allow `mem::forget`. After forgetting a pinned value, nothing should dereference its address afterwards. If your design requires the destructor to run for memory safety, that's a bug in the design (use scoped APIs instead).

---

## Exercises

Try each before opening the answer.

**1. Does this compile?**
```rust
let mut x = 5;
let p = Pin::new(&mut x);
*p += 1;
```
<details><summary>Answer</summary>

Not quite: `E0596: cannot borrow p as mutable`. Writing through a `Pin` goes through `DerefMut::deref_mut(&mut p)`, so the binding must be `let mut p`. With that fix it compiles, because `i32: Unpin` means `Pin::new` is allowed and `Pin<&mut i32>` implements `DerefMut`.
</details>

**2. This works for `struct Counter { count: u32 }`, but breaks when you add a `PhantomPinned` field. Why?**
```rust
fn bump(mut self: Pin<&mut Self>) { self.count += 1; }
```
<details><summary>Answer</summary>

`Pin<&mut T>` only implements `DerefMut` when `T: Unpin`. Adding `PhantomPinned` makes `Counter: !Unpin`, and rustc reports `E0594: cannot assign to data in dereference of Pin<&mut Counter>` (`DerefMut` is not implemented). Fix: `unsafe { self.get_unchecked_mut().count += 1 }` (fine, as long as `count` isn't structurally pinned), or use `pin-project` and write `*self.project().count += 1`.
</details>

**3. What's wrong here?**
```rust
impl<F> Drop for Wrapper<F> {
    fn drop(&mut self) {
        let _ = std::mem::take(&mut self.inner);   // inner is structurally pinned
    }
}
```
<details><summary>Answer</summary>

It moves a structurally pinned field. `inner`'s pin contract lasts until `F::drop` runs, but the `take` moves it to a temporary, so `F::drop` runs at the wrong address. Leave `inner` alone: drop glue will drop it in place right after `Wrapper::drop` returns.
</details>

**4. Why is it unsound to offer both of these?**
```rust
fn project(self: Pin<&mut Self>) -> Pin<&mut F> { /* map_unchecked_mut */ }
fn take(self: Pin<&mut Self>) -> Option<F> { unsafe { self.get_unchecked_mut().inner.take() } }
```
<details><summary>Answer</summary>

`project` promises `inner` is structurally pinned (never moved), `take` moves it out. Pick one: keep the projection and remove `take`, or keep `take` and stop handing out `Pin<&mut F>` (the field isn't pinned). If you want "clear it", use `Pin::set(None)` on a pinned `Option` instead; it drops in place.
</details>

**5. Why does `let data = vec![1, 2, 3]; let slice = &data[..]; fut.await;` *not* illustrate the self-reference problem?**
<details><summary>Answer</summary>

The `Vec`'s elements live on the heap, so `slice` points into that heap allocation, which doesn't move when the future (and thus the `Vec` header) moves. Use an inline array (`[1, 2, 3]`) or a reference to the local itself to get a real self-reference.
</details>

**6. Is an `async` block ever `Unpin`?**
<details><summary>Answer</summary>

No. `async` blocks and `async fn` futures are always `!Unpin`, because the compiler conservatively assumes they might hold borrows across `.await`. Pin them (`Box::pin` / `pin!`) before polling.
</details>

**7. A colleague writes `let fut: Box<dyn Future<Output = ()>> = ...; fut.await;` and gets `cannot be unpinned`. Fix it.**
<details><summary>Answer</summary>

`Box<T>: Future` requires `T: Unpin`, and `dyn Future` isn't. Use `Pin<Box<dyn Future<Output = ()>>>` (create it with `Box::pin(...)`).
</details>

---

## Version Notes

The examples in this guide need Rust **1.85+** (edition 2024, `Waker::noop`). Individual features arrived over time:

| Feature | Stable since |
|---------|-------------|
| `Pin`, `Unpin`, `PhantomPinned`, `Box::pin`, `Pin::set`, `Pin::get_ref` | 1.33 |
| `Pin::into_inner` | 1.39 |
| `std::task::Wake` (`Arc`-based wakers) | 1.51 |
| `std::task::ready!`, `std::future::poll_fn` | 1.64 |
| `std::pin::pin!` | 1.68 |
| `async fn` in traits | 1.75 |
| `Waker::noop` | 1.85 |

**On the horizon:** the language is experimenting with first-class pin syntax (`&pin mut T`, "pin ergonomics") to make `Pin<&mut T>` less awkward, including automatic reborrowing and built-in field projection that could one day replace `pin-project`. It is unstable and its details may change, so everything in this guide still reflects how you write pin code today.

**Crates:** `pin-project` 1.x (proc-macro, full checks) and `pin-project-lite` (declarative macro, lighter compile). `futures` and `tokio` provide `ready!` and `pin!` equivalents for older compilers.

---

## Summary

### Key Concepts

| Concept | Meaning |
|---------|---------|
| `Pin<P>` | Wrapper guaranteeing the pointee won't move |
| `Unpin` | Marker trait: "pinning doesn't matter for this type" |
| `!Unpin` | Type that must not be moved once pinned |
| Structural pinning | Pinning a struct implies pinning certain fields |
| Pin projection | Getting `Pin<&mut Field>` from `Pin<&mut Struct>` |
| `PhantomPinned` | Marker to make a type `!Unpin` |
| `PinnedDrop` | Drop implementation with `Pin<&mut Self>` |

### Decision Tree

```
Do I need pinning?
├── Is the type self-referential or contains futures? 
│   ├── Yes → Needs pinning
│   └── No → Probably doesn't need pinning (Unpin is fine)
│
└── Where should I pin?
    ├── Need to return/store/erase type? → Box::pin
    ├── Local usage, performance matters? → Stack pin (pin!/Pin::new_unchecked)
    └── In a struct with other fields? → Use pin-project for projections
```

### Rules of Thumb

1. **Most types are Unpin** - Don't add pinning complexity unless needed
2. **Use pin-project** - Don't write manual projections
3. **Prefer Box::pin for simplicity** - Optimize later if needed
4. **#[pin] means "can't move"** - Don't pin fields you need to take/swap
5. **Drop happens in place** - The pin guarantee on a value lasts until its destructor has run; a structurally pinned field's guarantee outlasts `Wrapper::drop`, so never move it there either

### Further Reading

- [std::pin documentation](https://doc.rust-lang.org/std/pin/)
- [pin-project crate](https://docs.rs/pin-project)
- [Rust Async Book - Pinning](https://rust-lang.github.io/async-book/04_pinning/01_chapter.html)
- [Jon Gjengset's Pin explanation](https://www.youtube.com/watch?v=DkMwYxfSYNQ)
