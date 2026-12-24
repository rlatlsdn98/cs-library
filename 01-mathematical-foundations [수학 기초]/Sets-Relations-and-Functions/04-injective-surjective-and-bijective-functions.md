# Injective, surjective and bijective functions [단사함수, 전사함수와 전단사함수]

[Mathematical foundations](../README.md) / Sets, relations and functions / Lesson 4

Three students need seats. Each student receives exactly one seat number. Can two students receive the same number? Will every seat be used?

## 1. Specify the function

A function f from A to B, written f: A → B, assigns exactly one output in B to every input in A. A is the **domain**, B the **codomain**, and f(A) = {f(x) ∣ x ∈ A} the **image**.

Let A = {Mina, Jun, Sol}. In the table, the output tuple lists their assignments in that order.

| Outputs | Codomain | Injective? | Surjective? |
| --- | --- | --- | --- |
| (1, 2, 3) | {1, 2, 3, 4} | Yes | No |
| (1, 1, 2) | {1, 2} | No | Yes |
| (1, 1, 2) | {1, 2, 3} | No | No |
| (1, 2, 3) | {1, 2, 3} | Yes | Yes |

## 2. Count inputs for each output

- **Injective** means each target has at most one input. Equivalently, f(x) = f(y) implies x = y. Two different students sharing a seat disprove injectivity.
- **Surjective** means each target has at least one input. Equivalently, f(A) = B. One unused seat disproves surjectivity.
- **Bijective** means both conditions hold. Each seat has exactly one student.

Compare the first and last rows. Removing seat 4 from the codomain changes surjectivity while leaving every assignment intact.

## 3. Check finite assignments in Python

```python
def classify(outputs, codomain):
    image = set(outputs)
    if not image <= codomain:
        raise ValueError("Output outside the codomain")
    return len(image) == len(outputs), image == codomain

assert classify([1, 2, 3], {1, 2, 3, 4}) == (True, False)
assert classify([1, 1, 2], {1, 2}) == (False, True)
```

## 4. Practice

Four students receive seats from {1, 2, 3, 4}. If the assignment is injective, could a seat be empty? What if a fifth seat becomes available?

<details>
<summary>Check your answer</summary>

Four distinct assignments use all four seats. With five seats, exactly one stays empty. For finite sets of equal size, injectivity and surjectivity imply each other.

</details>
