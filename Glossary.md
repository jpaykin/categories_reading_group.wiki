This is a collection of terms defined by Awodey, with section/page numbers.

*Category* (1.3, Def 1.1; p. 4) := A tuple of the following:
  * Objects
  * Arrows
  * Each arrow has a domain Object and a codomain Object
  * Closed under composition
  * With identity arrows (that is, for every Object `A`, there is at least one `f : A -> A`)
  * Composition is associative
  * Identity arrows are the identity of the composition operation

*Functor* (1.4.6, Def 1.2; p. 8) := A functor `F` is a pair of functions (which I'll call `F1 : Obj(C1) -> Obj(C2)` and `F2 : Arr(C1) -> Arr(C2)`):
  * `F2(f : A -> B) : F1(A) -> F1(B)`
  * `F2(unit_A) : unit_F1(A)`
  * `F2(g \circ f) : 

*Monotone* (1.4.3; p. 6) := A function `f : A -> B` over posets `A` and `B` is *monotone* when:
  * If `a <= b`, then `f(a) <= f(b)`.

*Poset* (1.4.3; p. 6) := A set `A` with a binary relation `<=` with the following properties:
  * `a <= a`
  * If `a <= b` and `b <= c`, then `a <= c`.
  * If `a <= b` and `b <= a`, then `a = b`.