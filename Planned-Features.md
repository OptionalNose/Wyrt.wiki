Type aliasing (typedef):
```
type Foo = u8;
type Bar = Foo;
```

Aggregate Types:
```
type Foo = struct {
    tag: FooTag,
    data: FooData,
};

type FooTag = enum(u8) {
    signed,
    unsigned,
};

type FooData = union {
    s: u8,
    u: i8,
};
```
(I haven't decided yet whether to add Tagged Unions).

Compile-Time Execution:
```
macro PrintFnType<fmt: []const u8> type
{
	var ret: type = fn() void;

	var i: usize = 0;
	while(i < fmt.len) {
		if(fmt[i] == '%') {
			i += 1;
			switch(fmt[i]) {
			case('u') => {
				i += 1;
				switch(fmt[i]) {
				case('8') => ret.args ++= {.type = u8 };
				case('1') => {
					i += 1;
					if(fmt[i] != '6') @compileError<"Invalid Format String">;
					ret.args ++= {.type = u16};
				},
				case('3') => {
					i += 1;
					if(fmt[i] != '2') @compileError<"Invalid Format String">;
					ret.args ++= {.type = u32};
				},
				case('6') => {
					i += 1;
					if(fmt[i] != '4') @compileError<"Invalid Format String">;
					ret.args ++= {.type = u64};
				},
				else => @compileError<"Invalid Format String">;
			},
			else => @compileError<"Invalid Format String">;
			}
		}

		i += 1;
	}

	return ret;
}

macro print<fmt: []const u8> &PrintFnType<fmt>
{
	var f: PrintFnType<fmt> = {};

	var arg_count: usize = 0;
	var i: usize = 0;
	while(i < fmt.len) {
		if(fmt[i] == '%') {
			i += 1;
			switch({fmt[i], fmt[i+1]}) {
			case {'u', '8'} => f.body ++= @interp<"print_u8(a", arg_count, ");\n">;
			[you get the gist]
			}

			arg_count += 1;
		}

		f.body ++= @interp<"putc(", fmt[i], ")\n">;
	}

	return &f;
}
```

Function Attributes:
```
var stdout: void;

fn puts(str: []const u8) usize
#clobber(stdout)
#precond(str.ptr != null)
#postcond(#return == str.len)
#extern;
```
And auto-generated, human-readable interface files (a la C headers, but you don't have to make edits in two places, and it is not just simply copy-paste).


