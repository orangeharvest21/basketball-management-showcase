# Basketball Management Simulator

An independent, AI-assisted basketball franchise management simulation, developed as a private browser-based personal software project.

**Development update: December 14, 2026** · [Development log](DEVELOPMENT_LOG.md)

## Project overview

The goal is to build a deep, persistent management simulation in which a user acts as both franchise general manager and head coach across many seasons. It combines a simulation engine, interactive management screens, financial and roster rules, and configurable delegation to automated staff.

The application is under active private development. This public repository is a technical portfolio, not a distribution of the game.

## Implemented capabilities

- Franchise and roster management across a 30-team simulated league.
- Multi-year player contracts, salary cap and roster constraints, free agency, and contract negotiations.
- Trades, drafts, draft-pick ownership, protections, conditional transfers, and swaps.
- Interactive 2D and text-based game viewing, lineup and rotation management, and in-game coaching decisions.
- Player development, scouting, staff management, facility investment, and franchise financial modeling.
- Configurable delegation, automated season progression, and event-based stopping and resuming.
- Save export, import, recovery mechanisms, and long-career continuation.
- Responsive management screens, searchable player information, comparison views, and mobile-friendly contract and statistics layouts.

These capabilities are implemented in the private project. They remain subject to iterative balancing, compatibility checks, and usability improvements.

## Technology

| Area | Technology |
| --- | --- |
| Front end | React, TypeScript |
| Build tooling | Vite |
| Simulation | TypeScript simulation engine |
| Testing | Automated scenario tests, regression tests, deterministic seeded simulations |
| Browser validation | Chromium automation and owner-led iPhone Safari playtesting |
| Development workflow | GitHub, AI-assisted implementation, independent review, and scoped integration |

## Engineering and quality assurance

Development is organized into scoped implementation phases with explicit acceptance criteria. I review proposed changes, compare results against fixed baselines, and keep simulation, data, and persistence changes separate from interface-only improvements where practical.

### Latest recorded validation milestone — December 14, 2026

| Validation | Recorded result |
| --- | --- |
| Targeted regression checks | 265/265 passed during the latest UI improvement phase |
| Management workflows | 28/28 met their defined interaction-count and manual-scroll targets on the final candidate |
| Responsive layout audit | 87 interface states across 8 viewport configurations; 696 measurements |
| Layout checks | No instances detected by the measured numeric wrapping, narrow-column, control clipping/size, and document overflow checks |
| Deterministic state comparison | 7/7 simulation comparisons matched |
| Business-state comparison | 7/7 financial and staff-related comparisons matched |
| Type checking and production build | Passed on the final UI candidate |
| Owner-led playtesting | Five seasons played on iPhone Safari using the preceding build |
| Development tracking | 186 consolidated engineering and feature backlog entries |

The latest UI candidate received conditional acceptance after an independent review of its source changes and recorded evidence. Some regression and browser checks were performed on intermediate revisions, rather than rerun together on the final revision. The five-season playtest preceded the latest fixes. Final-candidate iPhone Safari validation, some special dialog states, and performance targets remain open. Automated layout checks do not establish that every possible screen state is defect-free.

### Earlier recorded validation milestone — December 5, 2026

| Validation | Recorded result |
| --- | --- |
| Standard regression checks | 316/316 passed across the integrated validation sequence |
| Long-duration automated simulations | Two separate 50-season runs completed on an earlier candidate |
| Long-career continuity | Year 50 to Year 51 continuation verified on the final candidate of that milestone |
| iPhone Safari owner acceptance | Four checks passed, covering save loading, persistence and long-career progression |
| Type checking and production build | Passed for that release candidate |

The earlier 50-season runs preceded a final free-agency adjustment; subsequent checks included shorter runs, targeted scenarios, and Year 50-to-51 continuation. The two milestones concern different revisions and overlapping test scopes. Their test counts are not additive.

## AI-assisted development workflow

I coordinate development using ChatGPT and Gemini alongside GitHub. My role is to define requirements, prioritize features, review implementation decisions, evaluate test evidence, and perform acceptance checks.

The workflow emphasizes:

1. Clear specifications and bounded implementation tasks.
2. Separate implementation and review, with fixed integration baselines.
3. Reproducible scenario tests and deterministic state comparisons.
4. Preservation of existing functionality, save compatibility, and historical records.
5. Owner-led mobile playtesting and analysis of multi-season outcomes.
6. A consolidated backlog that distinguishes implemented, conditionally accepted, unverified, and unimplemented work.

Recent playtesting has helped identify improvement opportunities in player career modeling, contract-market behavior, franchise economics, generated-player diversity, and relationship management. These observations inform the next development phases rather than being presented as completed features.

## How I plan to use Grok

I am interested in adding Grok's coding and agent capabilities to this existing workflow as an additional implementation and independent-review partner. The validation results above are from the existing development workflow, not claimed results from Grok.

Planned applications include:

- Investigating long-running simulation issues and designing reproducible test cases.
- Reviewing player ability, development, aging, and retirement models.
- Improving game-statistics distributions, tactical effects, and AI decision-making.
- Analyzing contract markets, roster construction, and franchise financial models.
- Implementing bounded features and independently reviewing integration and persistence risks.
- Assisting with technical documentation, development planning, and progress tracking.
- Providing practical feedback on AI coding and agent workflows through sustained personal development.

This project provides a continuing workload with measurable outcomes, including regression results, deterministic comparisons, multi-season behavior, and mobile acceptance checks.

## Next steps

The next phases will focus on simulation realism and game depth: player evaluation and career progression, game statistics and award selection, contract and trade-market behavior, franchise economics, scouting, player interactions, annual events, and additional management choices. These are planned improvements, not completed features.

The project will continue to use targeted validation, longer multi-seed simulations where justified, and mobile playtesting before integrating major changes.

See [DEVELOPMENT_LOG.md](DEVELOPMENT_LOG.md) for a concise history of recorded milestones and remaining work.

## Project status and scope

This is an independent personal development project, not affiliated with, endorsed by, or sponsored by any professional sports league or commercial game publisher.

The application source code, game data, save files, internal development records, and private test deployments are intentionally not included in this public showcase. The portfolio describes development progress and technical validation without distributing the underlying application.
