# skillsbench-evaluator

> SkillsBench (arxiv 2602.12670) style Skill quality evaluator — 12-dimension scoring, 3-tier classification, CI/CD quality gate.

## Quick Start

Drop this skill into your `~/.workbuddy/skills/` directory:

```bash
cp -r skillsbench-evaluator ~/.workbuddy/skills/
```

## Usage

### Single Skill Evaluation
Trigger: `评测这个skill` / `skill评分` / `skill quality check`

### Batch Library Audit
Trigger: `所有skill打分` / `skill排行榜`

### CLI Quality Gate
```bash
python scripts/batch-scan.py ~/.workbuddy/skills/ --gate 7
```

## Scoring System

12 dimensions (0-1 each, max 12):
Frontmatter → Trigger Clarity → Role Definition → Instruction Structure → Freedom Levels → Output Format → Example Coverage → Gotchas → Constraints → Tool Control → Verification → Conciseness

## Three-Tier Classification

| Tier | Score | Global % |
|------|:---:|:---:|
| 🟢 Premium | 11-12 | ~2.5% |
| 🟡 Professional | 9-10 | ~25% |
| 🔴 Foundation | 0-8 | ~75% |

## Based On

- [SkillsBench](https://arxiv.org/abs/2602.12670) — Google's benchmark of 47,150+ skills
- [skill-audit](https://github.com/maximiliandekorsy/skill-audit) — Claude Code skill quality framework

## License

MIT
