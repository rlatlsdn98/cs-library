# Subsets, unions, intersections and complements [부분집합, 합집합, 교집합과 여집합]

[Mathematical foundations](../README.md) / Sets, relations and functions / Lesson 1

Who solved at least one problem? Let U = {Mina, Jun, Sol, Ari} be the whole class. The students who solved problem A form the set A = {Mina, Jun}. For problem B we have B = {Jun, Sol}.

## 1. Membership and inclusion

A set records distinct elements. Order and repetition make no difference. Jun ∈ A says that Jun is an element of A. Writing {Jun} ⊆ A says that every element of the singleton set {Jun} belongs to A.

We write X ⊆ Y when every element of X belongs to Y. One element in X missing from Y disproves inclusion. Mina shows that A ⊈ B.

Every set is a subset of itself. A **proper subset** X ⊊ Y also requires X ≠ Y. The empty set ∅ is a subset of every set because it has no element that could violate inclusion.

## 2. Combine the results

| Question | Operation | Result |
| --- | --- | --- |
| Who solved at least one? | Union A ∪ B | {Mina, Jun, Sol} |
| Who solved both? | Intersection A ∩ B | {Jun} |
| Who solved A only? | Difference A ∖ B | {Mina} |
| Who missed A? | Complement Aᶜ = U ∖ A | {Sol, Ari} |

Complements depend on the universe U. If a new student joins without solving either problem, A stays the same and Aᶜ grows.

## 3. Find students who solved neither

By De Morgan's law, (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ. A student outside the union must be missing from both lists.

```python
U = {"Mina", "Jun", "Sol", "Ari"}
A = {"Mina", "Jun"}
B = {"Jun", "Sol"}
assert A <= U and B <= U
assert U - (A | B) == (U - A) & (U - B) == {"Ari"}
```

## 4. Practice

Ari now solves B. Who solved exactly one problem? Does A ⊆ B hold?

<details>
<summary>Check your answer</summary>

(A ∪ B) ∖ (A ∩ B) = {Mina, Sol, Ari}. Mina still belongs to A alone, so A ⊆ B is false.

</details>
