The C* Programming Language (`cst`) is a programming language mixing modern Rust's syntax with C's memory control.

### Initial Syntax

```c
struct Vec<T> {
	T *ptr;
	usize len;
	usize cap;
}

impl<T> Vec<T> {
	Self new() {
		return Self::<T> { ptr: null, len: 0, cap: 0 };
	}

	void push(Self self, T value) {
		// WARN: Unimplemented!
	}
}

i32 main() {
	println("Hello, World from C*!");
	return 0;
}
```