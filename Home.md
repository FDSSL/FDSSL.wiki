# FDSSL (name pending) wiki.

Overall, the flow should look something like this.

## Define semantic domain
- We've been thinking: `Env -> Env -> (Env,Expr) -> Env`
- where `type Env = [(Key,Expr)]`
- and `type Expr = AST representation of a program`
- verbose semantic domain is: `UniversalEnv -> ShaderPassedEnv -> (ShaderEnv,ShaderExpr) -> ShaderResultEnv`
    - every shader gets the universal env, plus whatever prior environment the prior stage passes along, and the specific shader stage environment an expression is evaluated within (fragment, vertex, etc.).

## Concrete Syntax / Grammar

```
program := shader shader    -- simple Vertex -> Fragment program

shader := [Func] expr       -- a shader contains it's functions (decl & def) and it's primary expr (corresponding to main)

name := String

binop := + | - | * | / | == | != | >= | <= | < | >

baseType := Bool | Int | UInt | Float | Double
type     := baseType | baseType[int] | Vec n baseType | Mat n baseType    -- 2 <= n <= 4

typeDecl := name [name : type]  -- may or may not include this...

funcDecl  := name signature expr
signature := type | type -> signature

expr := bool | 
int | 
uint | 
float | 
double | 
(expr,...,expr) |           -- N-ary vector (tuple) or mat | 2 <= N <= 4
expr binop expr |           -- infix app
let name : type = expr \n expr |   -- let binding
name(expr,...,expr)         -- prefix app
name[int]                   -- structure access
//...\n                     -- single-line comment
/*...*/                     -- block comment
for (int) do (expr)         -- produces a value from evaluating expr 'int' times, e.x. let x = 1+x \n let x = 1+x \n ... let x = 1+x \n x
[expr]                      -- lists, which correspond to arrays
```

## Abstract Syntax & Parser
TODO...

## Type Checker & UV checker
- UV checking is going to be limited to what's defined within the pipeline, so it'll be a partial UV checke.

## Pretty printer
- from the AST, produce the corresponding GLSL program in concrete syntax.
- put together a wrapped WebGL app (or some other GL context) to demonstrate and observe whether output shaders behave as expected

## Report (Week 10)
TODO...
