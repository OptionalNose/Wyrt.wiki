The Language is Very Skeletal at this point, so for now the first program to write is:
```
fn main() u8
{
    return 0;
}
```
This does what you would expect.
Functions take the form of `fn name([arg_name: arg_type,]) return_type { body }`

We have variables:
```
fn main() u8
{
	var foo: u8;
	var bar: u8 = 8;

	foo = 6 + 7;
	foo *= 3;
	foo -= 4 + 5;

	bar /= 2;
	bar /= 2;

	foo += bar;
	return foo + 1;
}
```
This program exits with a value of 33.

And pointers:
```
fn main() u8
{
	const a: u8 = 2;
	var b: u8 = 5;
	var c: u8;

	foo(&a, &b, &c);

	return c;
}

fn foo(a: &const u8, b: &var u8, c: &abyss u8) void
{
	*b += *a;
	*b *= *b;
	*c = *b;
	return;
}
```

`&const` is a read-only ("constant") pointer

`&var` is a read-write ("variable") pointer

`&abyss` a write-only ("abyssal") pointer (i.e. you throw assigned values into the abyss and cannot read them back)

`&abyss` does not have an equivalent in most other programming languages.
You can use it, like we do here, as an output-only function argument
that does not need to be in any particular state before the function call
(you'd want to use this for an initialization function, for instance).
Once some more work has been done on the language, you would also be able to create `abyss` variables
to represent Memory Mapped IO.

`&var` will implicitly cast into `&const` and `&abyss` but `&const` and `&abyss` cannot cast into each other or `&var`.