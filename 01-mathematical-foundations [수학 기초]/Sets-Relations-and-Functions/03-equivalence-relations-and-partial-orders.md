# Equivalence relations and partial orders [동치관계와 부분순서]

[Mathematical foundations](../README.md) / Sets, relations and functions / Lesson 3

Mina solved {A}, Jun solved {B}, and Sol solved {A, B}. Mina and Jun earned the same score. Does either student's solution set contain the other's?

## 1. Test a relation

A binary relation R on X is a subset of X × X. Write xRy when (x, y) ∈ R. Each property below must hold for all x, y, z in X.

| Property | Condition |
| --- | --- |
| Reflexive | xRx |
| Symmetric | xRy implies yRx |
| Antisymmetric | xRy and yRx together imply x = y |
| Transitive | xRy and yRz together imply xRz |

Antisymmetry allows a pair in both directions only when the endpoints coincide. Equality satisfies both symmetry and antisymmetry.

## 2. Group students by score

An **equivalence relation** is reflexive, symmetric and transitive. Let xRy mean that x and y solved the same number of problems. Each property follows from equality of the counts.

The equivalence class [x] consists of all y with xRy. Here [Mina] = [Jun] = {Mina, Jun} and [Sol] = {Sol}. The classes partition the students. Everyone belongs to their own class, and two classes sharing a member coincide by symmetry and transitivity.

## 3. Order solution sets by inclusion

A **partial order** is reflexive, antisymmetric and transitive. Inclusion ⊆ on sets satisfies all three. Every set contains itself, mutual inclusion gives equal sets, and inclusion carries through a chain.

{A} and {B} are incomparable. Both lie below {A, B}. A **total order** additionally requires every pair to be comparable.

```python
from itertools import product

sets = [set(), {"A"}, {"B"}, {"A", "B"}]
assert all(x <= x for x in sets)
assert all(x == y for x, y in product(sets, repeat=2)
           if x <= y and y <= x)
assert all(x <= z for x, y, z in product(sets, repeat=3)
           if x <= y and y <= z)
```

## 4. Practice

On the students, define xRy to mean that x solved at most as many problems as y. Is R a partial order? Is it an equivalence relation?

<details>
<summary>Check your answer</summary>

Neither. Mina and Jun are distinct and related both ways, violating antisymmetry. Mina is related to Sol, but Sol is unrelated to Mina in the reverse direction, violating symmetry.

</details>
