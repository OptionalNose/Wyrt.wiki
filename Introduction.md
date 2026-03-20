## Hello World & Functions
```
fn cputs(str: &const u8) i32
#extern("puts")

fn main() u8
{
    discard cputs(c"Hello, World!");
    return 0;
}
```
This does what you would expect.

(The 'discard' keyword discards the return value of cputs)

Functions take the form of `fn name([arg_name: arg_type,]) return_type { body }`

## Variables
```
fn main() u8
{
	var foo: u8;
	var bar: u8 = 8;
        const baz: u8 = 5;

	foo = 6 + 7;
	foo *= 3;
	foo -= 4 + baz;

	bar /= 2;
	bar /= 2;

	foo += bar;
	return foo + 1;
}
```
This program exits with a value of 33.

## Pointers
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
They will also be useful for Memory Mapped IO once integer-to-pointer conversions are implemented.

`&var` will implicitly cast into `&const` and `&abyss` but `&const` and `&abyss` cannot cast into each other or `&var`.

## Arrays and Slices
Arrays can be declared with either an explicit or implicit (if initializer is present) length:
```
var foo: [4]u64;
const bar: [_]u64 = {1, 2, 3, 5};
```

Taking the address of an array results in a slice (ptr + len):
```
fn foo(a: []const u8) u8;
fn main() u8
{
        const bar: [_]u8 = {1, 2, 3, 4, 5};
        return foo(&bar);
}
```

Slices can be constant, variable, or abyssal.

In terms of ABI, Slices are treated as two separate function arguments, so that the following are equivalent:
```
fn memcpy(dest: &abyss u8, src: &const u8, count: u64) &abyss u8;
fn memcpy(dest: &abyss u8, src: []const u8) &abyss u8;
```

## Pointers to Arrays of Unknown Length (PAUL)
You can have a Pointer to an Array of Unknown Length (or what some other languages call a 'multi-item pointer')
```
const arr: [4]u16 = {8, 5, 7, 1};
var ptr: &const [_]u16 = &arr;

ptr += 1;
return ptr[2];
```
The above code sample returns the value `1`. PAULs are the only type that are allowed pointer arithmetic.

## Struct Types
```
fn foo(args: struct{x: u8, y:u8,})
{
        return args.x - args.y;
}

fn main()
{
        const args: struct{x: u8, y:u8,} = _{.x = 2, .y = 5};
        return foo(args);
}
```
Structs have the same ABI as C-structs

Structs with fields with the same names and types in the same order are equivalent.
Structs with fields with different names but the same types in the same order are compatible and are able to cast into each other.

## External Functions
```
fn printstr(str: &const u8)
#extern("puts")
```
## Strings
There are 3 types of String Literals:

* Normal String literals: "hello". These are slices where the character at [len - 1] is the last character of the string
* ZString Literals: z"hello". These are null-terminated slices where the character at [len - 1] is a null-terminator ('\0')
* CString Literals: c"hello". These are null-terminated pointers (i.e. identical to strings in C)

## Typedef
You can also declare new types with `typedef`:
```
typedef Foo = struct {x: u64, y: []const u16};
typedef Bar = u64
typedef Baz = u64
```
Typedef'd types are distinct from each other and will not coerce into one another (i.e. a Bar cannot implicitly turn into a Baz value) or into their backing type. However, they can be coerced from their backing type (i.e. `const bar: Bar = 5;` is valid).

## If Statements
```
if(<condition>) {
...
} else if(<condition>) {
...
} else {
...
}

if(<declaration>; <condition>)
if(<declaration>;)
```
If-Statements can have both Declarations and Conditions.
Declarations are the same as normal variable declarations and are scoped to the If-Statement.
The variable declared can be used in the Condition; or, if the Condition is omitted, the value of the Declaration is implicitly the Condition.