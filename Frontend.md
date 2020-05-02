# Frontend-ESTree

The frontend converts a validated abstract syntax tree (AST) in ESTree format to IR.  The input AST is _validated_, in the sense that Source restriction checks are assumed to have already been made.  (In practice, Sourceror Driver uses js-slang to parse the user program, so it is indeed validated already.)

In converting the ESTree to the IR format, the tree structure is largely preserved.  The main things that are done in the frontend are:
* Variable names are converted to their locations (i.e. local/global variable indices)
* Some local variables are put into synthesised struct fields so that they can be referenced (a local variable needs to be referenced if it is captured by a function in a manner where modifications might be made after the capture point (in Java terms, this means that the local variable is not "effectively final")
* Function closures are explicitly created
* Top-level code is transformed as per usual top-level transformation rules

## Structs in the IR

Source has five primitive types: undefined, number, boolean, string, function.  If we count the "unassigned" value as a separate primitive (which is the case for the IR), then there are six primitive types.

Sourceror's IR introduces a way for creating arbitrary new record types, which are composed of other types.  These record types are similar to Java objects &mdash; they are always placed in the heap (unless lifetime analysis moves them elsewhere) and held as references.  They are pure data types &mdash; there is no OOP support of any kind, but individual fields of a record can appear in the IR whenever variable names are allowed to appear (for example, the equivalent of `x.a = y.b;` is expressible in the IR).  They are strongly typed &mdash; it is possible to have two different record types that contain the same list of constituent types, and it is possible to be recursive (e.g. we can define a type that is morally equivalent to `L = Pair<T, L>`, which represents an infinite list).  However it is debatable whether being strongly typed in this sense was a good decision.  In Sourceror, such record types are called Structs.

The existence of Structs allows us to express local variables that need to be referenced in a closure &mdash; we simply synthesise a struct to place them inside.  In practice, every scope gets its own struct type, and its fields contain the local variables that might be captured.  (Currently _all_ fields, whether captured or not, go into a struct; this is inefficient and should be changed in the future.)

Structs may also be useful in the future to implement pairs and arrays.  There is a hope that an "extended" version of Source might be implemented &mdash; one that defines some syntax for creating records in the language.  This would be enabled when compiling libraries, so that pairs (and perhaps some of the stuff in external libraries) can be implemented without any compiler magic.  Source arrays may also be implemented using structs once Sourceror supports builtin raw arrays (a raw array is an unresizeable array, which is kind of like a Java array).  (Note that Source arrays, like JavaScript arrays, need to be automatically growable.)

## Architecture of this crate

In general, the frontend is a depth-first traversal of the ESTree with a "Context" parameter.  The context parameter contains the current map from names to locations, list of environments (i.e. structs that represents some scopes) visible to the current location, logging functionality, and a few other things.

The traversal is designed as methods on the context object (so we kind of do `context.parse_function(estree_func) -> ir::Func`).  This was somewhat of an experiment, on hindsight it might have been better to make the context be an explicit parameter like the design of the backend.  The problem with the current design is that the context object "knows too much" &mdash; it is involved in almost everything.

When entering a scope, names and variables are added to the context; when leaving a scope, those names and variables are removed so the original context is restored.

## Error handling

The error handling is rather messy in this crate.  Errors have a severity level that should be specified.

In general, we want to emit an error as soon as we know that there is an error &mdash; this allows us to provide the most specific information about the error.  As a rule of thumb, if a function returns `Option<T>` for some `T`, it means that no error has been emitted yet (so the caller is free to decide if it is an error).  However, if a function returns `Result<T, Error>` for some `T` (`Error` is an alias for `()`), it means that the error (if any) has already been emitted (so the caller should not emit another error message (though it might emit a note or hint)).

## Synthesising structs

Every scope (i.e. every block) gets its own struct to place local variables in.  Currently, every local variable goes into a struct.  However, it is expected that in the future, only captured variables that require references will be placed in a struct &mdash; other local variables simply exist on their own.  This should lead to significant speed-up in execution.