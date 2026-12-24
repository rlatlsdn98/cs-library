# Power sets and Cartesian products [멱집합과 데카르트 곱]

[Mathematical foundations](../README.md) / Sets, relations and functions / Lesson 2

A quiz offers problems A and B. A student can select any group of problems. A teacher can also record which student selected which problem. These questions lead to two different collections.

## 1. List every possible selection

The **power set** 𝒫(P) contains every subset of P. For P = {A, B},

𝒫(P) = {∅, {A}, {B}, {A, B}}.

The empty selection counts. So does the full selection. In particular, {A} ∈ 𝒫(P) means exactly that {A} ⊆ P.

For each of n problems, independently choose to include or exclude it. Multiplying the two choices across n positions gives 2ⁿ subsets. Even when n = 0, there is one selection, so 𝒫(∅) = {∅}.

## 2. Pair students with problems

The **Cartesian product** S × P contains every ordered pair (s, p) with s ∈ S and p ∈ P. For S = {Mina, Jun}, the product is

{(Mina, A), (Mina, B), (Jun, A), (Jun, B)}.

The first coordinate identifies a student. Swapping coordinates gives a pair in P × S. For finite sets, each student contributes one pair per problem, giving |S × P| = |S| · |P|. An empty factor leaves no pairs.

A record of actual selections is a subset of S × P. Such a subset is called a **relation** from S to P.

## 3. Generate both collections in Python

```python
from itertools import combinations, product

students = ["Mina", "Jun"]
problems = ["A", "B"]
choices = [set(c) for k in range(len(problems) + 1)
           for c in combinations(problems, k)]
pairs = list(product(students, problems))
assert len(choices) == len(pairs) == 4
```

## 4. Practice

Add problem C. How many choices can one student make? How many student–problem pairs exist? How many distinct records of selections are possible?

<details>
<summary>Check your answer</summary>

One student has 2³ = 8 choices. There are 2 · 3 = 6 pairs. Each pair can appear or be absent, so there are 2⁶ = 64 records. Equivalently, the two students independently choose among eight options each.

</details>
