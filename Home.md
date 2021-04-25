# FDSSL (name pending) wiki.

Overall, the flow should look something like this.

## Define semantic domain
- We've been thinking: `Env -> Env -> (Env,Expr) -> Env`
- where `type Env = [(Key,Expr)]`
- and `type Expr = AST representation of a program`
- verbose semantic domain is: `UniversalEnv -> ShaderPassedEnv -> (ShaderEnv,ShaderExpr) -> ShaderResultEnv`
    - every shader gets the universal env, plus whatever prior environment the prior stage passes along, and the specific shader stage environment an expression is evaluated within (fragment, vertex, etc.).

## Concrete Syntax
TODO...

## Abstract Syntax & Parser
TODO...

## Type Checker & UV checker
- UV checking is going to be limited to what's defined within the pipeline, so it'll be a partial UV checke.

## Pretty printer
- from the AST, produce the corresponding GLSL program in concrete syntax.

## Report (Week 10)
TODO...
