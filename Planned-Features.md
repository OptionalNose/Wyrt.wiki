## Weak Type Aliasing
```
alias Foo = u8;
alias Bar = u8;

const foo: Foo = 7;
const bar: Bar = foo;
```

## Pointers to Arrays of Unknown Length (PAUL)
```
const arr: [4]u16 = {8, 5, 7, 1};
var ptr: &const [_]u16 = (&arr).ptr;

ptr += 1;
return ptr[2];
```
The above code sample would return the value `1`. PAULs would be the only type that would be allowed pointer arithmetic.

## Unions, Enums, and Namespaces:
```
type FooTag = enum(u8) {
    signed,
    unsigned,
};

type FooData = union {
    s: u8,
    u: s8,
};

namespace http = {
    type Packet = struct {...};
    
    fn printPacket(packet: Packet) void
        #clobber(stdout)
    { ... }
};

const p: http::Packet = _{...};
http::printPacket(p);

```
(I haven't decided yet whether to add Tagged Unions).

## Function Attributes:
```
var stdout: void;

fn puts(str: []const u8) usize
#clobber(stdout)
#precond(str.ptr != null)
#postcond(#return == str.len)
#extern;
```

## Code Modules
Each `.w` file would declare publicly visible symbols (i.e. types and functions). The compiler will then create a separate file (`.wi`) with the declarations of those symbols. These are analogous to C's header files, except that they are not just fancy copy-paste, and since they are auto-generated you do not need to edit the declaration twice. The `.wi` files will be human-readable and editable (i.e. for bindings to external libraries).

Modules will be able to be imported via:
```
namespace c = #import "libc";

c::puts(c"Hello World!\n");

```

