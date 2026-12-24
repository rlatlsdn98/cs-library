# Function composition and inverses [합성함수와 역함수]

[Mathematical foundations](../README.md) / Sets, relations and functions / Lesson 5

A ticket system doubles a number and then adds three. Starting from 4 gives 11. To recover the original number, which operation should you undo first?

## 1. Read composition from right to left

For f: A → B and g: B → C, the **composition** g ∘ f maps A to C by (g ∘ f)(x) = g(f(x)). Each output of f must be a valid input to g.

Take f(x) = 2x and g(x) = x + 3, both from ℝ to ℝ.

| Expression | Rule | Value at 4 |
| --- | --- | --- |
| g ∘ f | 2x + 3 | 11 |
| f ∘ g | 2(x + 3) | 14 |

Order matters. Grouping three compatible functions is safe because both (h ∘ g) ∘ f and h ∘ (g ∘ f) send x to h(g(f(x))).

## 2. Undo a function

The identity function id_A returns its input. An **inverse** f⁻¹: B → A must satisfy both equations.

- f⁻¹ ∘ f = id_A
- f ∘ f⁻¹ = id_B

An inverse exists exactly when f is bijective. Surjectivity guarantees an input for every target, and injectivity makes that input unique. The notation f⁻¹(y) asks for the original input, whereas 1/f(y) takes a reciprocal when defined.

## 3. Reverse the steps in Python

For bijections, (g ∘ f)⁻¹ = f⁻¹ ∘ g⁻¹. Subtract three first, then divide by two.

```python
def encode(x):
    return 2 * x + 3

def decode(y):
    return (y - 3) / 2

assert decode(11) == 4
for n in range(-10, 11):
    assert decode(encode(n)) == n
    assert encode(decode(n)) == n
```

## 4. Practice

Change the domain and codomain of encode to the integers. Does it still have an inverse on the entire codomain? Which codomain would restore bijectivity?

<details>
<summary>Check your answer</summary>

Every output is odd, so 10 has no integer input. Choose the odd integers as the codomain. For each odd y, (y − 3)/2 is the unique integer input.

</details>
