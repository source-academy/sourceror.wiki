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

