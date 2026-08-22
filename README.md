# Lab 8 · Score analysis

**Week 08 · Arrays**  
**Theme:** Many values, one name  
**Type:** Lesson week


## Demo video (required)

Paste a link to a short video of you running this assignment (tool + code + run).
Work without a working video link is incomplete.

**Your demo:** _add your link here_


## Scenario
An array stores several values under one name. The index is the position; the value is `scores[i]`. Walk a small list of scores and keep running totals.

## Goals
- A fixed-size array of at least five numbers you chose
- Sum, average, and high (seed `hi` from `scores[0]`)
- Print **index and value** on the same line at least once
- Push + short demo + Canvas

## Starter
Use `main.cpp`. Put your name in the file-top comment.

## Environment
VS 2022 · **GitHub Codespaces** · Replit · library machines

## Procedure
1. Put five (or more) real scores in the array
2. Walk with `for (int i = 0; i < N; ++i)`
3. Keep `sum` and `hi`. Compute `avg` **after** the loop
4. Print each `i` and `scores[i]`, then the summary
5. Commit, push, short demo, Canvas

## Sample output
```
[0] 88
[1] 92
[2] 70
[3] 95
[4] 81
Avg: 85.2  High: 95
```

## Definition of done
- Compiles with zero errors
- Walk from 0 to N-1 — you did not read `scores[N]`
- Sum / avg / high printed
- Repo + short demo + Canvas

## Rubric (100)
| Criterion | Pts |
|-----------|----:|
| Runs correctly on a supported path | 40 |
| Meets prompt requirements | 30 |
| Index and value are both visible | 15 |
| GitHub + short demo video | 15 |

## Scope fence
1D arrays only. No pointers or files. Size is `const int N`.

## Tips
- `i` is not the score. `scores[i]` is
- Seed `hi` from `scores[0]`, not from 0 — negatives will lie
- Last legal index is `N - 1`

## Help (`/ring`)
After a real try, include: goal · what you tried · exact error · screenshot/repo · OS + tool.

## Getting started

1. Fork this repo on GitHub.
2. Clone your fork.
3. Compile and run:

```bash
g++ -std=c++17 -o program main.cpp && ./program
```

On Windows (Visual Studio), open `main.cpp` and use **Local Windows Debugger**.
4. Record a short demo that shows your tool, your code, and a real run.
5. Paste the video link in the **Demo video** section above.
6. Submit your fork URL on Canvas.
