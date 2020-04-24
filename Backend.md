# Backend-Wasm

This crate is the WebAssembly backend for Sourceror.  Backend-Wasm converts an IR program to a WebAssembly program.

Backend-Wasm also embeds a garbage collector into the WebAssembly program, since Source requires a garbage collector to work properly.  The garbage collector implementation is part of this crate.

## Structure of the WebAssembly program being emitted

This section explains the abstractions used by Sourceror to map IR to WebAssembly.  It assumes that you are familiar with the [WebAssembly specification](https://webassembly.github.io/spec/core/index.html), and the abstractions provided by WebAssembly.  In particular, you should be aware that:
* There are four places that can contain data in a running WebAssembly instance:
	* Global variables
		* Accessible from any function
	* Local variables (aka. registers)
		* Only accessible from the function where they are declared
		* You cannot take a reference to a local variable (so they act like registers)
		* The browser implementation will automatically decide how to map local variables to physical registers (and spill excess local variables onto the stack if necessary)
	* The (protected) stack
		* You cannot access any variable except the topmost one
		* You cannot access variables from parent scopes
	* Linear memory
		* Free-for-all block of unmanaged contiguous memory

Global variables and local variables are given a type (i32, i64, f32, or f64) specified in the WebAssembly binary.  All WebAssembly instructions have a type signature, specifying how the operate on the protected stack.  For example:
* The `i32.add` instruction has type `[i32, i32]  -> [i32]`, which means it consumes two i32s from the stack and replaces it with one i32
* The `i64.extend_i32_s` instruction has type `[i32]  -> [i64]`, which means it consumes one i32 from the stack and replaces it with one i32
* The `if bt` instruction has type `[i32] -> [bt]` where `bt` is any type (encoded as an immediate in the instruction itself), which means it consumes one i32 from the stack and replaces it with one `bt`.

This makes it possible for the browser to statically check that every instruction in the WebAssembly binary will never read values of the incorrect type from the protected stack.  This static check is known as _validation_ in WebAssembly.

In Source (and hence in the IR), there are some things that cannot be directly represented by the above abstraction:
* there are types like String and Any that won't fit into a 64-bit value
* there are type like Func that actually contain a pointer as well as the closure
* there are reference types like arrays and environments and pairs
	* so you need to be able to take a reference to them
	* they need to be garbage collected

To represent these things, we have to break up some IR types into multiple WebAssembly types, and in some cases make use of the linear memory.

### Object representation

The diagram below shows how each IR type is converted to WebAssembly:

<img src="https://user-images.githubusercontent.com/6948096/80186782-20d44580-8641-11ea-8721-1671692004e5.png" width="520">

Strings and Structs are reference types, so they point to some location in the linear memory:

<img src="https://user-images.githubusercontent.com/6948096/80187007-80caec00-8641-11ea-8550-b30429f332a8.png" width="600">

### Content of linear memory

We partition the linear memory like this:

<img src="https://user-images.githubusercontent.com/6948096/80186793-2598f980-8641-11ea-92ca-1d1f70e47f87.png" width="600">

The first diagram is the general partition of linear memory.  The second diagram shows the partitioning of the heap when using the Cheney memory manager.  The third diagram shows the partitioning of the heap when using the Leaky memory manager.  Memory managers are explained below.

The "stack" in this diagram is not the same as the protected stack mentioned above.  To make the distinction clear, we call this stack the _unprotected_ stack.  The protected stack is validated by the WebAssembly compiler in the browser, but the unprotected stack is not.  We will have to ensure on our own that we are interpreting the data in the unprotected stack correctly.

#### Unprotected stack

The unprotected stack currently is not used except for returning multiple values from a function (for example, when returning Any or Func).  Since WebAssembly does not support a function returning multiple values (unless the multi-value proposal is supported), we have to define our own calling convention for it.  In this case, we define that when returning multiple values from a function, the values should go onto the unprotected stack.  In the future, some escape analysis might allow us to place environments on the unprotected stack if they are captured only by functions that do not live longer than the callee.  For example, in this `map` function that transforms both elements of a pair using the same function:

```
function map(pr, f) {
    return pair(f(head(pr)), f(tail(pr)));
}

function add_two(pr) {
    const val = 2;
    const new_pr = map(pr, x => x + val); // #1
    return new_pr;
}
```

At the closure constructed at the line marked with `#1`, we need to take a reference to the surrounding environment (in particular, we need the `val` variable).  If the compiler can prove that the function `x => x + val` does not live longer than the invocation of the `map` function on the same line, then the environment need not be placed on the garbage collected heap.  We can instead place the environment on the unprotected stack.

#### String pool data

To minimise heap allocations and improve the speed of string manipulation, all compile-time string constants are deduplicated and placed in the linear memory.  This area of linear memory is initialised at load time and does not get modified throughout the execution of the program.

String pooling is a well-known technique popularised by Java.  It is more generally also called [string interning](https://en.wikipedia.org/wiki/String_interning), but string interning in general might apply to strings that are produced at runtime too.  In Sourceror, string interning is only applied for strings that are compile-time constants.  This allows us to generate the entire string pool at compilation time.

#### Heap

The heap is where all structs and environments are placed by default, unless through some optimisation techniques we can prove that it is correct to place it somewhere else.  

There are currently two heap manager implementations that have been written for Sourceror.
* `Cheney` &mdash; implementation of Cheney's garbage collector
* `Leaky` &mdash; keeps allocating memory, without reclaiming any old memory

Sourceror is currently compiled with Cheney enabled.  To use Leaky instead, you need to recompile Sourceror.  Leaky isn't useful in production, but may be useful when debugging Sourceror.

The heap manager has total control over the heap area of the linear memory, and is able to decide how to place allocations in the heap area.

The linear memory is growable upwards (towards higher memory addresses) not dissimilar to the way memory is _reserved_ first and then _committed_ in most operating systems.  WebAssembly allows us to commit memory as needed (up to the reserved amount) by growing the linear memory upwards.  By placing the heap at the rightmost end of the linear memory, we allow the heap manager to grow its heap when it needs to.  Both Cheney and Leaky supports growing the heap.

#### Memory alignment

All objects in the memory are 4-byte aligned.  The object representation on the heap is exactly the same as when the object is in local variables or on the protected stack.  When placing strings that have a length that is not a multiple of 4-bytes, additional padding is added.  Currently, string operations do not make any assumption about the content of the padding bytes (though maybe it might be possible to change this and instead provide a guarantee that padding bytes in strings must be zeroed).

#### Stack direction

Notably, the unprotected stack grows downards while Cheney's roots stack grows upwards.  This is a deliberate choice.  As the browser's WebAssembly implementation will insert bounds-checks to all linear memory accesses (unless optimised away), we are leveraging this check to detect a stack overflow with no additional overhead!

## Structure of this crate

The only public function in this module is this function in `lib.rs`:

```
fn run_backend(ir_program: &ir::Program, options: Options) -> wasmgen::WasmModule 
```

* `ir_program` &mdash; the IR representation of the program
* `options` &mdash; settings that control the WebAssembly binary that is produced
	* `options.wasm_multi_value` &mdash; whether we are allowed to use opcodes from the [WebAssembly multi-value proposal](https://github.com/WebAssembly/multi-value) (it makes returning the Any type faster because we won't need to spill into the linear memory)
	* `options.wasm_bulk_memory` &mdash; whether we are allowed to use opcodes from the [WebAssembly bulk memory operations proposal](https://github.com/WebAssembly/bulk-memory-operations) (it makes things like string concatenation faster, and might make the garbage collector faster if the garbage collector supports it)
* return value &mdash; the WebAssembly binary that is produced

The WebAssembly feature support is expected to be detected JavaScript code on the host before invoking Sourceror.  (However, it is not implemented yet.)

The main part of the backend is in `lib.rs` and `func.rs`, so you should probably start from there to get an idea of what the backend does.

### Main concepts (root and `func` module)

The crate root (`lib.rs`) sets up most of the miscellaneous sections in the WebAssembly binary, such as:
* the imported function to call for runtime errors
* imported functions requested by library code (currently not used until Sourceror gains module/import support)
* global variable for unprotected stack pointer
* string pool
* memory manager (fixed parts)

### Type conversion (`varconv` module)

### Garbage collector (`gc` module)