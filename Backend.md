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

### Main concepts (crate root)

The crate root (`lib.rs`) sets up most of the miscellaneous sections in the WebAssembly binary, such as:
* the imported function to call for runtime errors
* imported functions requested by library code (currently not used until Sourceror gains module/import support)
* global variable for unprotected stack pointer
* string pool
* memory manager construction

We are left with translating functions, and this is the most important part of the backend.

### Function conversion (`func` module)

Converting IR functions to WebAssembly is the bulk of the backend.

Translation is done recursively (depth-first traversal) &mdash every part of an IR function (e.g. blocks, statements, expressions) can be encoded independently of its nesting location (with a few caveats that can be abstracted away, mentioned below)).  In other words, we can generate the instructions that correspond to each part of an IR function by knowing only information about that part itself.  This lends nicely to a recursive depth-first traversal of the tree that the IR function represents.  The translation converts the tree into a sequence of instructions (encoded as an array by Wasmgen).

Most of the code in this module is dedicated to translating every kind of statement and expression into the corresponding instruction sequence.  They should be mostly self-explanatory when you read the code.

#### Meaning of comments

Throughout the backend, you will see comments like this one:

```
// net wasm stack: [source_type] -> [target_type]
encode_widening_operation(target_type, source_type, scratch, expr_builder);
```

The comment tells us how the function will change the protected stack.  In this case, this function will pop a value with type `source_type` from the protected stack, and push a value with type `target_type` onto the stack.  Note that `source_type` and `target_type` here refer to IR types &mdash; they may expand to a sequence of types in WebAssembly (for example, Any expands to i32 (tag) + i64 (data), and Undefined expands to nothing).  By convention, for IR types that expand to more than one WebAssembly type, the part that has lower addresses in linear memory is placed at the top of the stack (so for Any, the i64 will be pushed into the protected stack before the i32).

There are also functions that change multiple items on the protected stack, like this one:

```
// net wasm stack: [return_ptr, source_type] -> []
encode_store_memory(0, target_type, source_type, scratch, expr_builder);
```

By convention, the top of the protected stack is on the right.  So in the above example, `return_ptr` is pushed on the stack before `source_type`.  (We use types and values interchangeably for the comment &mdash; when we say `return_ptr` is on the stack, we of course expect the stack to contain a value that is of the type of `return_ptr`.)

Until such time Wasmgen gains the ability to track the type of the protected stack at compilation time, we will need to rely on such comments to try to ensure that we don't make mistakes.

#### Tracking state in the depth-first traversal

It is mentioned above that there are a few caveats to encoding function parts independently of their nesting location.  The main issue is the use of local variables.  Recall that local variables are local to functions, not blocks.  This means that all local variables must be declared at the start of a function.

To get around this problem, Wasmgen comes with a stack abstraction over local variable allocation called Scratch.  (It is called as such because it was originally only meant for scratch variables &mdash; the transient local variables that are only used within the code emitted by some things (e.g. when trying to pop the second value from the protected stack, we need to pop the topmost value into a scratch variable, then pop the second value (which is now the topmost value), and then push the scratch variable back onto the protected stack).  At that time, the IR was only able to declare local variables at the start of functions.  However, to make it easier to do optimisations on the IR (by having more expressive variable lifetimes), the IR was changed to be able to declare locals in any block.  This forced us to need to allocate and deallocate local variables at each block.)

Users of Scratch can do two kinds of operations:
* allocate a new local variable (`scratch.push_XXX`)
* deallocate the previously allocated local variable (`scratch.pop_XXX`)

It works as a stack &mdash; variables must be allocated and deallocated in a first-in-last-out (FILO) manner.  There is currently no way (in Scratch) to detect if the caller is not deallocating local variables in the correct order.  Things will just break if the order is wrong.  A fix (currently not implemented) could be to make `push_XXX` into some kind of scope guard, which will deallocate the variable at the end of the enclosing scope; in this case there will be no need to explicitly call `pop_XXX` anymore.

With this abstraction, we can simply pass a reference to the Scratch object when doing the depth-first traversal.

#### Context

There are two objects passed to every encoding function in `func.rs`.  They are `EncodeContext` and `MutContext`.

`EncodeContext` contains everything that will not change throughout the depth-first search.  This includes things like function types (for encoding `call` instructions), struct field types, the unprotected stack pointer, and some other things.  `EncodeContext` is [Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html) and so is passed by value into every function of the depth-first search.

`MutContext` contains everything that can change in the depth-first search.  This includes the Scratch instance, the types and associated WebAssembly local variable indices (localidx) of each IR variable encountered from the top of the function until the current scope, and a reference to the WebAssembly module (WasmModule) so that types can be appended to the type section whenever necessary.  It is passed by mutable reference into every function of the depth-first search.

[TODO: diagram with `mutctx.local_map` and `mutctx.wasm_local_map`]

### Type conversion (`varconv` module)

The `varconv` module contains WebAssembly instruction sequences for moving IR values between the protected stack, local variables, and the linear memory.  It also allows an optional type widening or narrowing.

(Note: Type widening is the conversion of an IR value from a specific type to the Any type.  Type narrowing is the conversion of an IR value from the Any type to a specific type.)

#### Protected stack &rightarrow; Local variable (`encode_store_local()`)

Pops the WebAssembly values representing the given IR value from the stack, and stores them in the given local(s).  The IR value may be optionally widened.

#### Protected stack &rightarrow; Linear memory (`encode_store_memory()`)

Pops the WebAssembly values representing the given IR value from the stack, and writes them to linear memory.  The IR value may be optionally widened.

#### Local variable &rightarrow; Protected stack (`encode_load_local()`)

Reads the IR value from the given locals, and pushes them onto the stack.  The IR value currently can be optionally narrowed, but this may be changed in the future when the `TypeOf` expression is changed to an `IfTypeOf` statement (that acts like `if(TypeOf(x) === v) { const x' = x; ... } else { ... }`).  If narrowing is enabled, it is _unchecked_ &mdash; there are no checks to ensure that the given Any contains the correct variant.

(Note: IfTypeOf guarantees by design that all narrowing conversions are valid, and it aids possible future type inference.)

#### Linear memory &rightarrow; Protected stack (`encode_load_memory()`)

Loads the IR value from the linear memory, and pushes them onto the stack.  The IR value currently can be optionally narrowed, but this may be changed in the future when the `TypeOf` expression is changed to an `IfTypeOf` statement.  If narrowing is enabled, it is _unchecked_ &mdash; there are no checks to ensure that the given Any contains the correct variant.

#### Protected stack &rightarrow; Protected stack (`encode_widening_operation()`)

Pops the WebAssembly values representing the given IR value from the stack, converts it to a wider representation, and pushes it back onto the stack.

This is used when encoding expressions to convert a narrow result (returned by a previous operation) into a wider value (require by the next operation).

#### Protected stack &rightarrow; Protected stack (`encode_narrowing_operation()`)

Pops the WebAssembly values representing the given IR value from the stack, converts it to a narrower representation, and pushes it back onto the stack.  The narrowing is checked &mdash you can specify what should be encoded if the value contained in the Any does not have the expected type.

This is used when encoding expressions such as the condition of an if-statement, where we need to assert the type of the given expression before converting it to a boolean type.

### Garbage collector (`gc` module)