# FDSSL Syntax and Semantics v2 (Aug. 2021)

Reworking of the syntax and semantics for FDSSL according to the concrete syntax (not the AST).

This is temporary, and will be used to update the primary wiki document once changes are done.

## Concrete Syntax

- **Bold** is a terminal.
- *Italic* is a non-terminal.
- * indicates 0 or more
- + indicates 1 or more
- [] indicates optional
- (...,*) indicates a tuple of elements

#### Uniform Declaration
- *uniform* := **uniform** **TypeName** *name*

Declares a uniform (external) reference to a value defined outside the scope of the shader program, while still being aware of its type. 

Ex. `uniform Mat4 uProjectionMatrix`

#### Type Synonyms
- *typeSynonym* := **type** **TypeName** **=** **TypeName** | **type** **typeName** **=** (**TypeName**,**TypeName**,*)

Used to declare a synonym for a feasible type in the existing language, or a tuple of types.

Ex. `type Count = Int` or `type I3 = (Int,Int,Int)`

#### Function
*function* := *name* : (**TypeName** *name*,*) -> ([**TypeName**], *) { *stmt*+ } | *name* : **TypeName** **=** *expr*

A function can take named arguments, or be constant, and resolves to 0 or more values.

Ex. `f1 : Int = 2 + 2` or `f2 : (Int x, Int y) -> Int = { ... }`

#### Statement
- *stmt* := these will be similar to what we already have

#### Expression
- *expr* := diff from statements, but should work relatively okay as is

#### Reference Name
- *name* := [a-z][a-zA-Z0-9_-]*

Starts with a lowercase a-z, and refers to a function or value.

## Semantics
Define evaluation for all constructs that will be listed above, and merge into the primary document. This will be our reference when updating the core language itself.