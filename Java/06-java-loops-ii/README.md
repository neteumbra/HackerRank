# HackerRank Challenge #07: Java Loops II

| Domain | Key Concepts | Difficulty | Recommended Docs |
| :---: | :---: | :---: | :---: |
| [Java README](../README.md) | Loops, Arithmetic Series, Math.pow | Easy | [Oracle Java For Loops](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html) |

---

## Problem Statement

We use the integers $a$, $b$, and $n$ to create the following series:

$$(a + 2^0 \cdot b), (a + 2^0 \cdot b + 2^1 \cdot b), \dots, (a + 2^0 \cdot b + 2^1 \cdot b + \dots + 2^{n-1} \cdot b)$$

You are given $q$ queries. For each query, print the series corresponding to the given $a$, $b$, and $n$ values as a single line of space-separated integers.

- **Input Format:** The first line contains an integer $q$, denoting the number of queries. Each of the next $q$ lines contains three space-separated integers: $a$, $b$, and $n$.
- **Constraints:**
  - $0 \le q \le 500$
  - $0 \le a, b \le 50$
  - $1 \le n \le 15$
- **Output Format:** For each query, print the corresponding series on a new line.

---

## Final Solution

🌐 [View RAW Java file](./Solution.java)

> **IDE Execution Screenshot:**

<img width="1080" height="437" alt="image" src="https://github.com/user-attachments/assets/58fddce7-ae91-4641-b737-0f1ffe3584a8" />

---

## Solution Explanation & Approach

I am not very good at math, but I know that many complex formulas can be simplified. 

Instead of trying to calculate powers of 2 directly with `Math.pow()` or overcomplicating the math behind the series formula, I searched online for ways to simplify it. I realized that $a$ doesn't actually need to store its initial separate value once the loop starts. So, we can just accumulate the result directly into $a$. 

By updating `a += b` at each step and then doubling `b` (`b *= 2`) for the next iteration, we naturally reproduce the powers-of-two multiplier progression ($1b, 2b, 4b, 8b \dots$) and keep adding it to the running sum in $a$ without needing any complex math formulas.

---

## Screenshot


<img width="733" height="625" alt="image" src="https://github.com/user-attachments/assets/d19f42e0-f885-49fb-8dc9-ff0b4c97cb2a" />


---

<div align="center">

| [⬅️ Challenge #06](../06-java-loops-i/README.md) | [Challenge #08 ➡️](../08-java-datatypes/README.md) |
| :---: | :---: |

</div>
