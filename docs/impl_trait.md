# `impl Trait` in Rust: Practical Patterns

Use `impl Trait` when a function should accept or return a value through a
trait without making callers spell out its concrete type. The examples below
focus on choosing the right signature and avoiding the common surprises.

## Accept any matching type

Use `impl Trait` in an argument when the function needs one capability and
doesn't need to name the type elsewhere:

```rust
use std::fmt::Display;

fn log(value: impl Display) {
    println!("{value}");
}
```

Each `impl Trait` argument is independent, so these may be different types:

```rust
fn compare_labels(left: impl Display, right: impl Display) {
    println!("{left} / {right}");
}
```

Use a named generic when two arguments must have the *same* type or another
bound needs to refer to that type:

```rust
fn keep_first<T: Display>(first: T, _second: T) -> T {
    first
}
```

Choose named generics for relationships; use argument-position `impl Trait`
for independent inputs.

## Return one hidden type

Use `impl Trait` in a return type when the function chooses the implementation
but callers only need its behavior:

```rust
fn ids() -> impl Iterator<Item = usize> {
    0..5
}
```

This returns one concrete iterator type. It does **not** create a trait
object, allocate, or add dynamic dispatch by itself.

Every return path must produce the same concrete type, even if the paths
produce values implementing the same trait. If the paths really need
different types, choose an enum wrapper or erase the difference with a trait
object:

```rust
fn numbers(reverse: bool) -> Box<dyn Iterator<Item = i32>> {
    if reverse {
        Box::new((0..5).rev())
    } else {
        Box::new(0..5)
    }
}
```

The boxed version allows different iterator types, but adds allocation and
dynamic dispatch. If the alternatives are known and allocation matters, an
enum can keep dispatch static.

## Keep or drop an input lifetime with `use<...>`

When the return borrows an input, list that lifetime:

```rust
fn words<'a>(text: &'a str) -> impl Iterator<Item = &'a str> + use<'a> {
    text.split_whitespace()
}
```

The iterator contains slices of `text`, so it cannot outlive `text`.

Sometimes a function reads a borrow but returns something that owns all its
state. Use `use<>` to keep that return independent of the input:

```rust
fn offsets<'a>(text: &'a str) -> impl Iterator<Item = usize> + use<> {
    0..text.len()
}

fn use_offsets_after_text_is_gone() {
    let offsets = {
        let text = String::from("Rust");
        offsets(&text)
    };

    assert_eq!(offsets.collect::<Vec<_>>(), [0, 1, 2, 3]);
}
```

`offsets` uses `text` to get its length, then returns a `Range<usize>` that
stores no reference. On Rust 2024, without `use<>`, the return is considered
tied to the input lifetime and cannot escape that block.

If type or const parameters are in the signature, include all of them in the
list:

```rust
fn array_items<T, const N: usize>(
    values: [T; N],
) -> impl Iterator<Item = T> + use<T, N> {
    values.into_iter()
}
```

For `fn f<'a, T, const N: usize>(...)`, use `use<'a, T, N>` to include the
lifetime too, or `use<T, N>` to leave only `'a` out. `use<>` cannot be empty
when type or const parameters are in scope. This syntax is available in all
editions starting with Rust 1.82; Rust 2024 has different default lifetime
capture behavior than earlier editions. See the
[Edition Guide examples](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html).

## State guarantees callers need

Add bounds that are part of the API, rather than relying on what the current
hidden type happens to implement:

```rust
use std::future::Future;

fn background_work() -> impl Future<Output = ()> + Send + 'static {
    async {}
}
```

- `+ Send` lets callers move the returned value to another thread.
- `+ 'static` means it contains no non-`'static` borrows. It does not mean
  the value lives forever or is globally allocated.

For borrowed returns, state the lifetime:

```rust
fn first_word<'a>(text: &'a str) -> impl Iterator<Item = &'a str> + use<'a> {
    text.split_whitespace().take(1)
}
```

Changing the hidden implementation is usually fine if it still meets the
declared bounds. Removing a bound callers rely on, or changing which
lifetimes the return captures, can break them.

## `impl Trait` in trait methods

A trait method can let each implementation choose its return type:

```rust
trait Search {
    fn matches(&self, query: &str) -> impl Iterator<Item = usize>;
}
```

This is useful for generic callers and can avoid boxing. It cannot be called
through `dyn Search`, because each implementation may return a different
concrete iterator type. If only some methods need the concrete type, keep
those methods for sized callers:

```rust
trait Search {
    fn name(&self) -> &str;

    fn matches(&self, query: &str) -> impl Iterator<Item = usize>
    where
        Self: Sized;
}
```

Now `dyn Search` can call `name`, while generic or concrete callers can also
call `matches`. If runtime dispatch for `matches` is required, return a
uniform type such as `Box<dyn Iterator<Item = usize> + '_>`.

An `async fn` in a trait also returns an implementation-chosen future. Generic
callers can use it directly; for `dyn` dispatch, expose a boxed future or a
separate object-safe method. If callers need the future to be `Send`, express
that in the trait signature.

## Where `impl Trait` does not work

`impl Trait` is not a general-purpose type placeholder. On stable Rust, don't
use it directly for:

- a local variable's type (`let value: impl Trait = ...`);
- a struct or enum field;
- a function's named return type in another signature.

For a field or reusable named type, use a concrete wrapper or a boxed
trait object. Type-alias `impl Trait` is a separate, toolchain-sensitive
feature; check its current status before relying on it.

## Quick choices

| Situation | Signature pattern |
|---|---|
| One input needs a capability | `fn f(x: impl Trait)` |
| Two inputs must have the same type | `fn f<T: Trait>(x: T, y: T)` |
| Return one hidden implementation | `fn f() -> impl Trait` |
| Return different types at runtime | Enum, or `Box<dyn Trait>` |
| Return value borrows from input | `-> impl Trait + use<'a>` |
| Return should not retain the input borrow | `-> impl Trait + use<>` |
| Caller needs thread safety | Add `+ Send` explicitly |
