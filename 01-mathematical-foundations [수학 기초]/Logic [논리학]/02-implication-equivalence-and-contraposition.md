# Implication, equivalence and contraposition [함의, 동치와 대우]

[Mathematical foundations](../README.md) / Logic / Lesson 2

[Lesson 1](01-propositions-boolean-operators-and-truth-tables.md) ended with a question about a music player. Do these two rules say the same thing?

1. If the song is playing, a source is available.
2. If a source is available, the song is playing.

Imagine pausing a downloaded song. The file is still available. The first rule holds, but the second fails. That single example tells us the direction of the arrow matters.

## 1. Implication

Let **p** mean “the song is playing” and **q** mean “a source is available.” The first rule is the **implication** p → q, read “if p, then q.” We call p the **antecedent** and q the **consequent**.

To build its truth table, ask what would break the rule.

| p | q | p → q | What the player is doing |
| :-: | :-: | :-: | --- |
| T | T | T | Playing with a source |
| T | F | F | Reporting playback without a source |
| F | T | T | Idle with a source available |
| F | F | T | Idle without a source |

**An implication is false only when p is true and q is false.** When p is false, the rule puts no requirement on q. Logicians call the implication *vacuously true* in those rows.

The same rule gives us two ways to describe the relationship.

- **p is sufficient for q.** Under the rule, knowing the song is playing is enough to conclude that a source is available.
- **q is necessary for p.** The song can play **only if** a source is available.

Watch where “only if” points. “p only if q” means p → q. “p if q” means q → p.

## 2. Equivalence

Two formulas are **logically equivalent** when they have the same truth value for every assignment of their inputs. We write ≡ between equivalent formulas.

The only violation of p → q is p ∧ ¬q. Negating that violation gives us a way to express the rule using familiar Boolean operators.

**(p → q) ≡ ¬(p ∧ ¬q) ≡ (¬p ∨ q)**

What if we want to require both directions? The **biconditional** p ↔ q means “p if and only if q,” often shortened to “p iff q.”

**(p ↔ q) ≡ (p → q) ∧ (q → p)**

| p | q | ¬p ∨ q | p → q | q → p | p ↔ q |
| :-: | :-: | :-: | :-: | :-: | :-: |
| T | T | T | T | T | T |
| T | F | F | F | T | F |
| F | T | T | T | F | F |
| F | F | T | T | T | T |

The columns for ¬p ∨ q and p → q match all the way down. That's how we verify logical equivalence. By comparison, p ↔ q is true in a **particular row** whenever p and q agree. To establish p ≡ q, we'd need p ↔ q to be true in **every row**.

For the player, p ↔ q would rule out pausing a downloaded song. That's a stronger requirement than the original one.

## 3. Contraposition

Suppose the player has no source. Could the song be playing? If it were, we'd have exactly the combination that breaks our rule. So the song must be idle.

This reasoning uses the **contrapositive**. Reverse the arrow and negate both propositions.

| Form | Formula | Music player rule |
| --- | --- | --- |
| Original | p → q | If playing, a source is available. |
| Converse | q → p | If a source is available, the song is playing. |
| Inverse | ¬p → ¬q | If idle, no source is available. |
| Contrapositive | ¬q → ¬p | If no source is available, the song is idle. |

The original and its contrapositive are equivalent. We can prove this with the rewrite from section 2.

1. Rewrite ¬q → ¬p as ¬(¬q) ∨ ¬p.
2. Cancel the double negation to get q ∨ ¬p.
3. Swap the operands of OR to get ¬p ∨ q, which is equivalent to p → q.

The converse and inverse are also equivalent to each other. The paused download from the opening breaks both while satisfying the original rule.

### A proof with integers

**Claim.** For every integer n, if n² is even, then n is even.

The contrapositive is easier to prove. If n is odd, then n² is odd. Write n = 2k + 1 for some integer k. Squaring gives

**n² = (2k + 1)² = 4k² + 4k + 1 = 2(2k² + 2k) + 1.**

Since 2k² + 2k is an integer, the result is odd. This proves the contrapositive and therefore the original claim.

## 4. Check the rule in code

Suppose a test checks whether a snapshot of the player obeys the original rule. With Boolean inputs, Python can express p → q directly as ¬p ∨ q.

```python
def valid_state(playing: bool, source_available: bool) -> bool:
    return (not playing) or source_available


assert valid_state(True, True)
assert not valid_state(True, False)
assert valid_state(False, True)  # A paused download is valid.
assert valid_state(False, False)
```

What if someone simplifies the check to `playing == source_available`? Boolean equality implements ↔. The third test catches the change because the player is idle while the file is available.

## 5. Practice

1. A build can be released only if its tests pass. Let r mean “the build is released” and t mean “its tests pass.” Write the implication and its contrapositive. Do passing tests guarantee a release?
2. Give a counterexample to the converse of “If an integer is divisible by 4, then it is even.”
3. Negate “If a request succeeds, then the server logs it.” What would you look for in a test?
4. A download badge should appear exactly when a local copy exists. Let b mean “the badge appears” and c mean “a local copy exists.” Write the rule and list both ways it can fail.

<details>
<summary>Check your answers</summary>

1. **r → t** and **¬t → ¬r**. Passing tests are necessary for release. A build can pass and still be waiting for approval.
2. The converse says every even integer is divisible by 4. **6** is even and leaves a remainder of 2 when divided by 4.
3. **The request succeeds and the server fails to log it.** Look for a successful request with no corresponding log entry. In symbols, ¬(p → q) ≡ p ∧ ¬q.
4. **b ↔ c**. The badge can appear for a missing copy, or it can be absent for an existing copy.

</details>
