# postmortems

Short debugging write-ups, mostly from building
[KhanalChess](https://github.com/exosphere8/KhanalChess), my DevOps portfolio
project. Each one keeps the detours: what I thought, why it was wrong, what was
really going on, and the habit I'm changing because of it.

| Date | Post | Project | In one line |
|---|---|---|---|
| 12 Oct 2026 | [The plot that mixed degrees and radians](the-plot-that-mixed-degrees-and-radians.md) | [Balancing sculpture](https://github.com/exosphere8/balancing-sculpture) | The physics was right on the first run; every detour was at a boundary. |
| 14 Nov 2026 | [pip freeze put pytest in my image](pip-freeze-put-pytest-in-my-image.md) | KhanalChess | A requirements file that mixed runtime and dev tools. |
| 14 Nov 2026 | [A rule counts once I have seen it block](a-rule-counts-once-i-have-seen-it-block.md) | KhanalChess | Two throwaway PRs to prove the required checks really block a merge. |
| 14 Nov 2026 | ["Done" is not evidence](done-is-not-evidence.md) | KhanalChess | "Passes" with no output, a wrong filename, and one failing command run three times. |
| 14 Nov 2026 | [The six spaces I could not see](the-six-spaces-i-could-not-see.md) | KhanalChess | An auto-indented last line in `ci.yml` and an edit that was never saved. |
| 15 Nov 2026 | [Green is not the same as seen](green-is-not-the-same-as-seen.md) | KhanalChess | Six PRs merged before I had looked at the checks. |
| 15 Nov 2026 | [Pre-mortem: my first CD pipeline to Render](premortem-first-cd-pipeline-to-render.md) | KhanalChess | What I expected to break, written before any deploy code existed. |

A **pre-mortem** is written before a risky change: it lists what I expect to go
wrong, so each prediction can be checked against what actually happens.

---

Written content is licensed under [CC BY 4.0](LICENSE); code snippets are also
available under MIT.
