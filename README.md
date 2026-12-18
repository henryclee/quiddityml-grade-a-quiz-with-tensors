# Grade a quiz with tensors

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

One comparison and two sums grade every answer of a whole class at once. Score the class, find the top students and find out what the hardest question says about the answer key.

![Grade a quiz with tensors](images/step-5.png)

## What I found

Broadcasting was used when scoring, comparing a table of (10,8) against the answer key of (8,) the answer key was implicitly broadcast to match (10,8).

The most common answer on the hardest question suggests that this question misled many students.

The top 3 might change if the key's answer for this question were to change, as everyone who chose this incorrect answer would get +1, and everyone who got it right initially would get -1.

## What I built

Your code marks every answer against the key in one comparison and turns the counts into percentages. It finds the top three students and the question where most of the class gave the same answer, one the key marks wrong.

## Skills

- Broadcasting
- Reductions
- topk
- Comparisons

## Run it

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb
```

---

Built step by step on [QuiddityML](https://quiddityml.com), the ML course where you learn by building. PyTorch, Unit 2: Tensor Operations.
