This is a collection of terms defined by Awodey, with section/page numbers.

*Category* (1.3; p. 4) := A tuple of the following:
  * Objects
  * Arrows
  * Each arrow has a domain Object and a codomain Object
  * Closed under composition
  * With identity arrows (that is, for every Object `A`, there is at least one `f : A -> A`)
  * Composition is associative
  * Identity arrows are the identity of the composition operation

*Monotone* (1.4.3; p. 6) := A function `f : A -> B` over posets `A` and `B` is *monotone* when:
  * If `a <= b`, then `f(a) <= f(b)`.

*Poset* (1.4.3; p. 6) := A set `A` with a binary relation `<=` with the following properties:
  * `a <= a`
  * If `a <= b` and `b <= c`, then `a <= c`.
  * If `a <= b` and `b <= a`, then `a = b`.