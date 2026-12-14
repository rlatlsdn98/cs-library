# Propositions, Boolean operators and truth tables [명제, 논리 연산자와 진리표]

[Mathematical foundations](../README.md) / Logic / Lesson 1

Imagine you're building a music player. You want a song to play when it's **downloaded or the device is online**, but only if **the user hasn't paused playback**.

What should happen if the song is downloaded, the device is offline, and the user presses pause? Keep that case in mind. We'll use it to catch a bug that comes down to a pair of parentheses.

## 1. What is a proposition?

A **proposition** is a statement that has exactly one truth value in classical logic, either **true (T)** or **false (F)**. A false statement still counts as a proposition.

| Expression | Proposition? | Why? |
| --- | --- | --- |
| 7 is prime. | Yes | True. Its only positive divisors are 1 and 7. |
| 9 is even. | Yes | False. Dividing 9 by 2 leaves a remainder of 1. |
| Is the device online? | No | A question asks for information. |
| Pause the song. | No | A command requests an action. |
| x > 3 | Depends on context | With x unspecified, this is an open sentence. Setting x to 5 makes it true. |

You don't have to **know** a statement's truth value for it to be a proposition. A particular song is either downloaded on your device at this instant or it isn't, even if you haven't checked.

### From sentences to symbols

Fix one song, one device and one moment. Give each basic statement a short name.

| Symbol | Statement |
| --- | --- |
| p | The song is downloaded. |
| q | The device is online. |
| r | Playback is paused. |

We treat each statement as an **atomic proposition**, a single unit in our model. Combining atomic propositions with logical operators gives us a **compound proposition**.

## 2. Boolean operators

A Boolean operator takes one or more truth values and produces a truth value. **NOT** takes one input. **AND**, **OR** and **XOR** each take two.

| Operator | Symbol | Read aloud | When is the result true? |
| --- | --- | --- | --- |
| NOT | ¬p | not p | p is false |
| AND | p ∧ q | p and q | Both are true |
| OR | p ∨ q | p or q | At least one is true, including both |
| XOR | p ⊕ q | p exclusive or q | Exactly one is true |

### NOT reverses a truth value

| r | ¬r |
| :-: | :-: |
| T | F |
| F | T |

Our variable r means “playback is paused.” The player needs permission to continue, so we use **¬r**. When the user presses pause, r becomes true and ¬r becomes false.

### AND, OR and XOR side by side

A **truth table** lists every possible combination of input truth values and the result for each combination. Read one row at a time.

| p | q | p ∧ q | p ∨ q | p ⊕ q |
| :-: | :-: | :-: | :-: | :-: |
| T | T | T | T | F |
| T | F | F | T | T |
| F | T | F | T | T |
| F | F | F | F | F |

The first row settles a common ambiguity in everyday language. If the song is downloaded **and** the device is online, the player can still play it. We want inclusive OR, **p ∨ q**. Using XOR would make the song unavailable as soon as both sources were available.

XOR fits a different question. If two switches can each be on or off, do their positions differ?

## 3. Build a truth table from a rule

Start by splitting the playback rule into two conditions.

1. A source is available if the song is downloaded or the device is online. Write **p ∨ q**.
2. Playback is allowed only while the player is unpaused. Write **¬r**.

Both conditions must hold. In this simplified player, satisfying both is enough to play the song.

**Play = (p ∨ q) ∧ ¬r**

### Step 1. List every input combination

Each input can take two values. With n distinct Boolean inputs, there are **2ⁿ rows**. Three inputs give 2 × 2 × 2 = 8 rows. Count distinct inputs only. The expression ¬r is determined by r, so it doesn't add another input.

To avoid missing a combination, alternate p every four rows, q every two rows and r every row.

### Step 2. Evaluate one operation per column

Fill in the source column and the unpaused column first. Then apply AND to those two columns.

| p | q | r | Source available (p ∨ q) | Unpaused (¬r) | Play |
| :-: | :-: | :-: | :-: | :-: | :-: |
| T | T | T | T | F | F |
| T | T | F | T | T | T |
| T | F | T | T | F | F |
| T | F | F | T | T | T |
| F | T | T | T | F | F |
| F | T | F | T | T | T |
| F | F | T | F | F | F |
| F | F | F | F | T | F |

### Step 3. Check the result against the original rule

The opening question corresponds to **row 3**. The downloaded song gives us a source, but the user pressed pause.

~~~text
(T ∨ F) ∧ ¬T
= T ∧ F
= F
~~~

Now scan every row where r is true. The final column is always false. That confirms the pause button works for every combination of sources. Row 8 checks another important case. Releasing pause can't make a missing song available.

## 4. Catch a bug in code

Here are two Python expressions using Boolean variables. Which one implements the table?

~~~python
# A
play = downloaded or online and not paused

# B
play = (downloaded or online) and not paused
~~~

Python evaluates `not` before `and`, and `and` before `or`. That means A groups the conditions as `downloaded or (online and not paused)`. The pause check applies only to the online source.

| Downloaded | Online | Paused | A | B |
| :-: | :-: | :-: | :-: | :-: |
| T | F | T | T | F |

**B implements the rule.** In A, a downloaded song can keep playing while paused. This single row is a **counterexample**. One disagreement proves that the two expressions behave differently. To prove they agree using a truth table, you'd need matching outputs on every row.

You can turn that counterexample into a test. In Python, an `assert` raises an error if its condition is false.

~~~python
def should_play(downloaded, online, paused):
    return (downloaded or online) and not paused

assert should_play(True, False, True) is False
assert should_play(False, True, False) is True
assert should_play(False, False, False) is False
~~~

## 5. Practice

1. Which of these are propositions? Give each proposition's truth value.
   - A. Every multiple of 4 is even.
   - B. Choose a number.
   - C. x + 1 = 4, with x unspecified.
   - D. 15 is prime.
2. A form accepts exactly one contact method. Let e mean “email is selected” and s mean “SMS is selected.” Write the acceptance rule. What happens when both are selected?
3. Build a truth table for **(p ∨ q) ∧ ¬(p ∧ q)**. Which operator from section 2 has the same output?
4. A player has four Boolean inputs. How many rows would its full truth table need? What if one input appears twice in the formula?

<details>
<summary>Check your answers</summary>

1. A is true because 4k = 2(2k) for every integer k. D is false because 15 = 3 × 5. Both are propositions. B is a command and C needs a value for x.
2. **e ⊕ s**. Selecting both makes the result false, so the form rejects that combination.
3. The final column matches XOR. The first condition requires at least one true input. The second rules out two true inputs.

| p | q | p ∨ q | p ∧ q | ¬(p ∧ q) | (p ∨ q) ∧ ¬(p ∧ q) |
| :-: | :-: | :-: | :-: | :-: | :-: |
| T | T | T | T | F | F |
| T | F | T | F | T | T |
| F | T | T | F | T | T |
| F | F | F | F | T | F |

4. Four distinct inputs give 2⁴ = 16 rows. Repeating an input leaves the count unchanged because its value stays the same throughout each row.

</details>

**Next topic:** Implication, equivalence and contraposition. Start by thinking about whether “If the song is playing, a source is available” means the same thing as “If a source is available, the song is playing.”
