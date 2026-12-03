# Reborrowing in Rust: Lending Out a `&mut`

**Estimated reading time: ~6 minutes**

## 1. The Puzzle

```rust
fn add_one(x: &mut i32) {
    *x += 1;
}

let mut n = 0;
let r = &mut n;
add_one(r);
add_one(r); // why does this compile?
```

A `&mut` cannot be copied (there may only be one). Passing a non-`Copy` value to a function normally **moves** it, so the second call should fail with "use of moved value". It compiles because Rust quietly rewrites the call as `add_one(&mut *r)`. That rewrite is a **reborrow**.

---

## 2. What a Reborrow Is

Read `&mut *r` from right to left:

1. `r` is a `&mut i32`.
2. `*r` is the `i32` it points to.
3. `&mut *r` borrows that `i32` mutably again, producing a **new, temporary `&mut`**.

Think of `r` as the only key to a room. A reborrow **lends** the key for a while. Until the borrower is done, you cannot use `r`. Afterwards, `r` works again.

```rust
let r = &mut n;

let temp = &mut *r; // lend the key
*temp += 1;
// *r += 1;         // error: r is lent out to `temp` (still used below)
*temp += 1;         // last use of temp: the loan ends here

*r += 1;            // fine, we have the key back
```

---

## 3. The Compiler Does It for You... Sometimes

Rust inserts `&mut *r` automatically **only when the parameter type is written as `&mut Something`**. If the parameter is a generic `T`, Rust has no hint that a reference is wanted, so it passes `r` itself, which **gives it away** (a move):

```rust
fn takes_ref(_: &mut i32) {}
fn takes_any<T>(_: T) {}

let r = &mut n;
takes_ref(r);          // lent: Rust passes `&mut *r`
takes_any(r);          // GIVEN AWAY: r is moved
*r += 1;               // error[E0382]: use of moved value: `r`
```

Fix it by lending by hand: `takes_any(&mut *r)`.

The same trap appears with `impl Trait` parameters, `Some(r)`, and `let s = r;`. Adding a type, as in `let s: &mut i32 = r;`, makes it a reborrow again.

> Compiler jargon, in case you meet it in error messages or docs: a place where the expected type is known (like a typed function parameter) is a *coercion site*, and the inserted `&mut *r` is a *reborrow adjustment*. You do not need these terms to use reborrowing.

---

## 4. Handing Out a `&mut` From a Method

A struct that holds a `&mut` can hand it out in three ways. Only two of them compile:

```rust
struct Holder<'a> {
    r: &'a mut i32,
}

impl<'a> Holder<'a> {
    // 1. LEND: the result is only valid while `self` is borrowed.
    fn get(&mut self) -> &mut i32 {
        &mut *self.r
    }

    // 2. GIVE AWAY: the result lives for the full 'a, but `self` is consumed.
    fn into_inner(self) -> &'a mut i32 {
        self.r
    }

    // 3. LEND, BUT PRETEND IT IS A GIFT: rejected by the compiler (see below).
    // fn bad(&mut self) -> &'a mut i32 {
    //     &mut *self.r   // error: lifetime may not live long enough
    // }
}
```

Sections 4.1 and 4.2 show how to use the two that work. Section 4.3 explains why the third is rejected.

### 4.1 Using `get`: lending

```rust
let mut n = 10;
let mut h = Holder { r: &mut n };

let a = h.get();   // lend a short-lived &mut out of h
*a += 1;           // last use of `a`: the loan ends here

let b = h.get();   // fine: h can lend again
*b += 1;
```

You can only have one loan at a time, because each `get()` borrows `h` mutably for as long as its result is alive:

```rust
let a = h.get();
let b = h.get();   // error[E0499]: cannot borrow `h` as mutable more than once
*a += 1;
*b += 1;
```

### 4.2 Using `into_inner`: giving away

```rust
let inner = h.into_inner(); // `h` is consumed, we now own the key itself
*inner += 1;
// h.get();                 // error[E0382]: borrow of moved value: `h`
```

The payoff is that the result is no longer tied to `h`, so it can escape the function where `h` lives:

```rust
fn make(n: &mut i32) -> &mut i32 {
    let h = Holder { r: n };
    h.into_inner()          // OK: the full lifetime of `n` comes along
}

fn make_bad(n: &mut i32) -> &mut i32 {
    let mut h = Holder { r: n };
    h.get()                 // error[E0515]: cannot return value referencing local variable `h`
}
```

`get` returns a loan on the local `h`, and `h` dies at the end of the function. `into_inner` hands over the original reference, which outlives `h`.

### 4.3 Why `bad` is rejected

`bad` differs from `get` only in the return type, but that one lifetime changes everything. Two lifetimes are in play:

- `'a`: how long the *original* reference inside `Holder<'a>` is valid. It is long: as long as `n` stays borrowed.
- `'s`: how long one particular `&mut self` call borrows `h`. It is short: roughly the time the result is in use.

Thanks to lifetime elision (*an elided output lifetime is the lifetime of `&self` / `&mut self`*), `get` is really:

```rust
fn get<'s>(&'s mut self) -> &'s mut i32   // result lives as long as the borrow of h
```

while `bad` explicitly asks for the long one:

```rust
fn bad<'s>(&'s mut self) -> &'a mut i32   // result lives as long as `n` is borrowed
```

**Why that is dangerous.** The borrow checker only knows `h` is still borrowed if the result's lifetime is linked to the borrow of `h`.

- With `get` the link exists: while `a` is alive, `h` stays mutably borrowed, so a second `h.get()` is an error (E0499, shown in 4.1).
- With `bad` the link is gone: the borrow of `h` would end as soon as the call returns, so this would compile:

```rust
let a = h.bad();
let b = h.bad();   // allowed: `a` does not keep `h` borrowed
*a += 1;
*b += 1;           // two live &mut to the same i32: undefined behaviour
```

**How the compiler stops it.** It checks the body of `bad` itself. The reborrow `&mut *self.r` goes through `self`, which is only borrowed for `'s`, so it can live at most `'s` and cannot be stretched to `'a`:

```rust
fn bad(&mut self) -> &'a mut i32 {
    &mut *self.r // error: lifetime may not live long enough
}
```

In short: inside `&mut self` you only hold the key on loan, so you can only lend it onwards for a shorter time. To hand out the long lifetime you must give the key away, as `into_inner` does.

**Is `&mut self` itself the reborrow?** Not quite. The call `h.get()` borrows `h` (an automatic `&mut h`). The reborrow is `&mut *self.r` *inside* the method: it goes through `self`, which is only a `&'s mut Holder`, so the result cannot outlive `'s`. Writing just `self.r` as the return value does not help either: the return value is a place where Rust inserts the reborrow for you (see section 3), so you get the same "lifetime may not live long enough" error.

**Rule of thumb:** a shared `&T` can be copied out for the full lifetime. A `&mut T` can only be **lent** (short) or **given away** (long, by consuming or `take`-ing it).

---

## 5. `Option<&mut T>` Is Not Reborrowed Automatically

Auto-reborrow works on a plain `&mut T`, not on types that merely contain one. An `Option<&mut T>` is moved:

```rust
fn g(_: Option<&mut i32>) {}

fn f(mut opt: Option<&mut i32>) {
    // g(opt); g(opt);                    // error: opt moved by the first call
    g(opt.as_deref_mut());                // lends
    g(opt.as_deref_mut());                // fine
}
```

`as_deref_mut()` is the "reborrow" method for `Option<&mut T>`. For your own wrapper structs, write a `fn reborrow(&mut self) -> Wrapper<'_>` method.

---

## 6. Walking a Structure With a `&mut` Cursor

```rust
struct Node {
    val: i32,
    next: Option<Box<Node>>,
}

fn last_mut(mut cur: &mut Node) -> &mut Node {
    while cur.next.is_some() {
        cur = cur.next.as_mut().unwrap(); // reborrow into the next node, then replace cur
    }
    cur
}
```

Overwriting `cur` is allowed even though the new value borrows from the old `*cur`: the old reference is gone, so nothing can observe the old loan.

---

## 7. Two-Phase Borrows: `v.push(v.len())`

`push` needs `&mut v`, yet the argument `v.len()` reads `v`. It works because the automatic `&mut v` is only a *reservation* at first (readers are still allowed) and becomes a real mutable borrow when `push` actually runs.

```rust
v.push(v.len());                 // OK: automatic borrow
// Vec::push(&mut v, v.len());   // error: an explicit `&mut v` is a normal borrow
```

---

## 8. Gotcha: Returning a Borrow From One Branch

```rust
fn get_or_insert(map: &mut HashMap<u32, String>) -> &mut String {
    if let Some(v) = map.get_mut(&1) {
        return v;
    }
    map.insert(1, String::new()); // stable Rust: error[E0499]
    map.get_mut(&1).unwrap()
}
```

Stable Rust (1.100) rejects this: because `v` is returned, the borrow from `get_mut` is treated as alive on *every* path, including the one that calls `insert`. The newer borrow checker (Polonius-style) accepts it, and this repo's nightly does, but don't rely on that. Portable fixes:

```rust
map.entry(1).or_default()                                        // entry API
if map.contains_key(&1) { return map.get_mut(&1).unwrap(); }     // look up twice
```

---

## Cheat Sheet

| You write | What Rust does |
|---|---|
| `f(r)` where `f(_: &mut T)` | lends: `&mut *r` |
| `f(r)` where `f<U>(_: U)` | gives away (move) |
| `&mut *r` | explicit lend |
| `fn m(&mut self) -> &mut X` | lends, tied to the `self` borrow |
| `fn m(self) -> &'a mut X` | gives away, full lifetime |
| `opt.as_deref_mut()` | lends out of an `Option<&mut T>` |
| `v.push(v.len())` | two-phase borrow |

**Mental model:** a `&mut` is a unique key. You can **lend** it (short, you are locked out meanwhile) or **give** it away (long, you lose it). Most surprises come from Rust choosing one when you meant the other.
