# Proposal Feedback

Just a collection of the relevant feedback we got from the class.

- could consider doing this as an internal DSL to
    - use combinator pattern for composing shaders
    - can use haskell's type system instead of having to write our own
- simple totality checker can verify there's a base case that we are converging on
- also for totality checker, structural recursion or SMT/SAT solver to reason about invariants (possibly one being termination)
    - can see if at least one arg is decreasing
- monads/typeclasses would probably help with typechecker
