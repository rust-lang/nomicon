# Higher-Rank Trait Bounds (HRTBs)

Rust's `Fn` traits are a little bit magic. For instance, we can write the
following code:

```rust
struct Closure<F> {
    data: (u8, u16),
    func: F,
}

impl<F> Closure<F>
    where F: Fn(&(u8, u16)) -> &u8,
{
    fn call(&self) -> &u8 {
        (self.func)(&self.data)
    }
}

fn do_it(data: &(u8, u16)) -> &u8 { &data.0 }

fn main() {
    let clo = Closure { data: (0, 1), func: do_it };
    println!("{}", clo.call());
}
```

If we try to naively desugar this code in the same way that we did in the
[lifetimes section][lt], we run into some trouble:

<!-- ignore: desugared code -->
```rust,ignore
// NOTE: `&'b data.0` and `'x: {` is not valid syntax!
struct Closure<F> {
    data: (u8, u16),
    func: F,
}

impl<F> Closure<F>
    // where F: Fn(&'??? (u8, u16)) -> &'??? u8,
{
    fn call<'a>(&'a self) -> &'a u8 {
        (self.func)(&self.data)
    }
}

fn do_it<'b>(data: &'b (u8, u16)) -> &'b u8 { &'b data.0 }

fn main() {
    'x: {
        let clo = Closure { data: (0, 1), func: do_it };
        println!("{}", clo.call());
    }
}
```

The lifetime `'a` in `call` is a parameter of the method. It's in scope inside
`call`, but we can't refer to it in the `where` clause on the `impl`. We want
`F` to accept a borrow of `self.data` for *any* lifetime the caller of `call`
chooses for `&self`.

This job requires The Magic of Higher-Rank Trait Bounds (HRTBs). The way we
desugar this is as follows:

<!-- ignore: simplified code -->
```rust,ignore
where for<'a> F: Fn(&'a (u8, u16)) -> &'a u8,
```

Alternatively:

<!-- ignore: simplified code -->
```rust,ignore
where F: for<'a> Fn(&'a (u8, u16)) -> &'a u8,
```

(Where `Fn(a, b, c) -> d` is itself just sugar for the unstable *real* `Fn`
trait)

`for<'a>` can be read as "for all choices of `'a`", and basically produces an
*infinite list* of trait bounds that F must satisfy. Intense. There aren't many
places outside of the `Fn` traits where we encounter HRTBs, and even for
those we have a nice magic sugar for the common cases.

In summary, we can rewrite the original code more explicitly as:

```rust
struct Closure<F> {
    data: (u8, u16),
    func: F,
}

impl<F> Closure<F>
    where for<'a> F: Fn(&'a (u8, u16)) -> &'a u8,
{
    fn call(&self) -> &u8 {
        (self.func)(&self.data)
    }
}

fn do_it(data: &(u8, u16)) -> &u8 { &data.0 }

fn main() {
    let clo = Closure { data: (0, 1), func: do_it };
    println!("{}", clo.call());
}
```

What if we put `'a` on the `impl` instead and wrote `fn call(&'a self)`?
That can work for this method, since its caller supplies the borrow. To see
the difference, consider a function that takes ownership of the closure and
borrows its data locally:

```rust
# struct Closure<F> { data: (u8, u16), func: F }
fn read<F>(clo: Closure<F>) -> u8
where F: for<'a> Fn(&'a (u8, u16)) -> &'a u8,
{
    *(clo.func)(&clo.data)
}
# fn do_it(data: &(u8, u16)) -> &u8 { &data.0 }
# assert_eq!(read(Closure { data: (7, 9), func: do_it }), 7);
```

With `fn read<'a, F>` and a bound of `F: Fn(&'a (u8, u16)) -> &'a u8`, the
caller could choose a lifetime longer than `clo` lives. With `for<'a>`, `F`
must also accept the short borrow made inside `read`. We copy the resulting
byte before `clo` is dropped.

[lt]: lifetimes.html
