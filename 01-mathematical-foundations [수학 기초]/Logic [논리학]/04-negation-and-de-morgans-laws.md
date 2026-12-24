# Negation and De Morgan's laws [부정과 드 모르간의 법칙]

[Mathematical foundations](../README.md) / Logic / Lesson 4

In [Lesson 3](03-predicates-universal-and-existential-quantifiers.md), Mina solved A and Jun solved B. Imagine a third student, Sol, who solved neither problem. Now “Every student solved at least one problem” is false. Mina and Jun can keep their scores. One empty row is enough.

## 1. What makes a negation correct?

The **negation** ¬p must be true in exactly the cases where p is false.

Consider “The score is at least 60.” Its negation is “The score is below 60.” Try 60 itself. The original statement is true, so a proposed negation such as “The score is at most 60” fails at the boundary.

## 2. De Morgan's laws

A form requires both a name and an email address. Let p mean “the name is present” and q mean “the email address is present.”

- **¬(p ∧ q) ≡ ¬p ∨ ¬q**. The form fails the requirement if either field is missing, including when both are missing.
- **¬(p ∨ q) ≡ ¬p ∧ ¬q**. If the form accepts either field, it fails only when both are missing.

| p | q | ¬(p ∧ q) | ¬p ∨ ¬q | ¬(p ∨ q) | ¬p ∧ ¬q |
| --- | --- | --- | --- | --- | --- |
| T | T | F | F | F | F |
| T | F | T | T | F | F |
| F | T | T | T | F | F |
| F | F | T | T | T | T |

Compare the middle pair of columns, then the last pair. Each pair agrees in every row. The mixed rows show why the operator must change when the negation moves inward.

## 3. Negating quantifiers

For a finite class, “everyone passed” joins individual results with AND. “Someone passed” joins them with OR. The same pattern gives two rules that also hold for infinite domains.

| Original | Negation | Meaning of the negation |
| --- | --- | --- |
| ∀x P(x) | ∃x ¬P(x) | At least one case fails. |
| ∃x P(x) | ∀x ¬P(x) | Every case fails. |

Return to the README exercise. Let S(s, p) mean “student s solved problem p.” Move the negation past one quantifier at a time.

1. **¬(∀s ∃p S(s, p))** denies the whole claim.
2. **∃s ¬(∃p S(s, p))** picks a student for whom the inner claim fails.
3. **∃s ∀p ¬S(s, p)** says **at least one student solved no problems**.

“Every student missed at least one problem” would be too weak to disprove the original claim. Mina and Jun each missed a problem, yet each solved one.

## 4. Find the counterexample in Python

```python
solved = {"Mina": {"A"}, "Jun": {"B"}, "Sol": set()}
problems = ["A", "B"]

everyone_solved_one = all(
    any(p in row for p in problems) for row in solved.values()
)
missed_everything = [
    name for name, row in solved.items()
    if all(p not in row for p in problems)
]

assert missed_everything == ["Sol"]
assert bool(missed_everything) == (not everyone_solved_one)
```

The list gives us the name of each student who disproves the claim. This is useful when a test fails and we need to know which input caused it.

## 5. Practice

1. Negate “The file is cached or the network is available.”
2. A rule says “Every successful request is logged.” Describe one request that violates it. Use R(x) for success and L(x) for logging.
3. Negate “There is a problem every student solved.” Could the original two-student table from Lesson 3 illustrate your answer?

<details>
<summary>Check your answers</summary>

1. The file is absent from the cache and the network is unavailable.
2. A request succeeds and goes unlogged. By the implication rule from [Lesson 2](02-implication-equivalence-and-contraposition.md), ¬(∀x (R(x) → L(x))) ≡ ∃x (R(x) ∧ ¬L(x)).
3. **∀p ∃s ¬S(s, p)**. For every problem, at least one student missed it. Yes. Jun missed A and Mina missed B.

</details>
