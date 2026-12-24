# Predicates, universal and existential quantifiers [술어와 전칭·존재 한정사]

[Mathematical foundations](../README.md) / Logic / Lesson 3

[Lesson 2](02-implication-equivalence-and-contraposition.md) used 6 as a counterexample to “Every even integer is divisible by 4.” What changes if we replace “every” with “at least one”? Now 8 settles the question in our favor.

## 1. Predicates and domains

Let **P(x)** mean “x is divisible by 4.” This is a **predicate**. The variable x is free until we give it a value or bind it with a quantifier. P(6) is false and P(8) is true.

The **domain** tells us which values x can take. Start with D = {4, 6, 8}.

## 2. Two ways to bind a variable

| Statement | Read it aloud | Result on D |
| --- | --- | --- |
| ∀x ∈ D, P(x) | Every member of D is divisible by 4. | False. 6 is a counterexample. |
| ∃x ∈ D, P(x) | At least one member of D is divisible by 4. | True. 4 and 8 are both witnesses. |

The **universal quantifier** ∀ requires every case to pass. The **existential quantifier** ∃ requires just one passing case, called a **witness**. More than one witness is fine.

If we restrict D to {4, 8}, both statements become true. The predicate stayed the same.

## 3. Why order matters

Let S(s, p) mean “student s solved problem p.” Let s range over the students and p over the problems in this table.

| Student | Problem A | Problem B |
| --- | --- | --- |
| Mina | Yes | No |
| Jun | No | Yes |

- **∀s ∃p S(s, p)** means every student solved at least one problem. Look across each row for a Yes. Mina can choose A and Jun can choose B.
- **∃p ∀s S(s, p)** means there is a problem everyone solved. Look for a column full of Yes entries. Neither column qualifies.

Read from left to right. In the first statement we know the student before choosing a problem. In the second we must choose one problem that works for everyone.

## 4. Check the table in Python

```python
solved = {"Mina": {"A"}, "Jun": {"B"}}
problems = ["A", "B"]

each_solved_one = all(any(p in row for p in problems) for row in solved.values())
one_solved_by_all = any(all(p in row for row in solved.values()) for p in problems)

assert each_solved_one
assert not one_solved_by_all
```

Python's `all` stops at the first failure and `any` stops at the first success. On an empty collection, `all([])` is true because there is no counterexample. `any([])` is false because there is no witness.

## 5. Practice

1. For D = {−2, 0, 3}, decide whether ∀x ∈ D, x² > 0 and whether ∃x ∈ D, x² > 0. Give evidence for each answer.
2. Change one No to Yes so that both statements about the students hold.
3. Over the integers, compare ∀x ∃y (y > x) with ∃y ∀x (y > x).

<details>
<summary>Check your answers</summary>

1. The universal statement is false because 0² = 0. The existential statement is true because (−2)² = 4.
2. Let Jun solve A too. Now A is a witness for the entire class. Letting Mina solve B also works.
3. The first is true. For each x choose y = x + 1. The second is false. For any proposed y, choose x = y and the strict inequality fails.

</details>

What would a row have to look like to disprove “Every student solved at least one problem”? [Lesson 4](04-negation-and-de-morgans-laws.md) turns that question into a rule for negation.
