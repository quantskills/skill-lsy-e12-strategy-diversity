[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **林木茂盛🌳** · Program: Cohort 4 (LSY-04) (`LSY04-E12`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# AI Strategy Diversity Constraint & Homogeneity Audit Skill

An empirical strategy-selection research skill that measures homogeneity across a fixed pool of AI-generated candidate strategies (120 strategies under fixed task/model/budget) using four-channel similarity (code, signal, position, return) and connected-component clustering (τ=0.70). Reports both structural gains (effective independent strategies 2 → 10; max pairwise correlation 0.955 → 0.679) and an honest negative OOS finding (no out-of-sample Sharpe improvement).

## Key Highlights

- Computes four-channel similarity matrices across code AST/structure, trade signals, holdings, and return series (`scripts/`).
- Contrasts unconstrained vs. diversity-constrained selection arms with rolling annual OOS and sensitivity scans (`outputs/`).
- Documents full experimental protocol, frozen baselines, platform logs, and failure boundaries (`docs/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `docs/`
- `outputs/`
- `platform/`
- `review/`
- `scripts/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Candidate strategy pools, backtest equity/position logs, and frozen benchmark outputs archived under `outputs/` and executed via PandaAI EVO.
- **Assumptions**: Four-channel similarity captures meaningful functional redundancy among candidate strategies evaluated over identical asset universes and fee schedules.
- **Parameters**: Similarity threshold (τ=0.70), channel combination weights, pool size (120), target selection count (10), and rolling annual OOS windows.
- **Limitations**: Empirical results show structural deduplication does not guarantee out-of-sample Sharpe improvement when underlying candidate alpha is weak.
- **Risk Boundary**: Diagnostic and research evaluation tool only; diversity constraints reduce concentration in-sample but cannot substitute for genuine OOS edge.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **林木茂盛🌳** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
