# Proposal Feedback

Just a collection of the relevant feedback we got from the class.
- This seems like a big project. Who is the user?

- What is the domain of the project? What is the functional concrete syntax? How will composition work?
- What is the error handling? Why not parametric polymorphism?

- This project will need to incorporate monads, functors and typeclasses, maybe parser combinators.

- could consider doing this as an internal DSL to
    - use combinator pattern for composing shaders
    - can use haskell's type system instead of having to write our own
- simple totality checker can verify there's a base case that we are converging on
- also for totality checker, structural recursion or SMT/SAT solver to reason about invariants (possibly one being termination)
    - can see if at least one arg is decreasing
- monads/typeclasses would probably help with typechecker
- You should use linear types.
- Why are you worried about undefined values?
- You might not really care about how data is transferred, as you're not the one doing the work (the GPU is!)
- However, you may find it useful to use Monads for type checking and translation.