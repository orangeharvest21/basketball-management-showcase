# Basketball Management Simulator

An independent, AI-assisted basketball franchise management simulation project, built as a browser-based personal software development project.

## Project overview

The goal is to build a deep, persistent management simulation in which users can manage a basketball franchise across many seasons. The project combines a simulation engine, an interactive management interface, financial and roster rules, and configurable delegation to automated staff.

The application is under active private development. This public repository is a technical portfolio, not a distribution of the game.

## Implemented capabilities

- Franchise and roster management across a 30-team simulated league
- Player contracts, salary cap constraints, and multi-year financial modeling
- Trades, drafts, free agency, and contract negotiations
- Season progression and long-term career simulation
- Configurable delegation and manual decision-making
- Save export, import, and career continuation
- Responsive management interface for desktop and mobile browsers

## Technology

| Area | Technology |
| --- | --- |
| Front end | React, TypeScript |
| Build tooling | Vite |
| Simulation | TypeScript simulation engine |
| Testing | Automated scenario tests, regression tests, deterministic seeded simulations |
| Browser validation | Chromium and iPhone Safari checks |
| Development workflow | GitHub, AI-assisted implementation and independent review |

## Engineering and quality assurance

Development is organized into scoped implementation phases with explicit acceptance criteria. Changes are tested against existing scenarios before integration. Long-running simulations help identify roster, contract, financial, and state consistency problems that short tests may not reveal.

### Recorded validation milestone — December 5, 2026

| Validation | Recorded result |
| --- | --- |
| Standard regression checks | 316/316 passed across the integrated validation sequence |
| Long-duration automated simulations | Two separate 50-season runs completed on an earlier candidate |
| Long-career continuity | Year 50 to Year 51 continuation verified on the final candidate |
| iPhone Safari owner acceptance | Four checks passed, covering save loading, persistence and long-career progression |
| Type checking and production build | Passed for the release candidate |

These results are summarized from private development records. The regression count includes incremental verification rather than a claim that every test was rerun together on the final revision. The two full 50-season runs preceded the final free-agency adjustment; subsequent validation covered shorter runs, targeted scenarios and Year 50-to-51 continuation. The figures are not a claim that the entire application is defect-free.

## AI-assisted development workflow

I coordinate development using ChatGPT and Gemini alongside GitHub. My role is to define requirements, prioritize features, review implementation decisions, evaluate test results and perform acceptance checks.

The workflow emphasizes:

1. Clear specifications and scoped implementation.
2. Independent review and reproducible testing.
3. Integration of verified changes while preserving existing functionality.
4. Long-term simulation and save compatibility checks.
5. Iterative improvements based on actual use.

## How I plan to use Grok

I am interested in adding Grok Build and Grok Bot to this existing workflow. I have not yet used Grok for this project.

Planned applications include:

- Implementing scoped improvements to the simulation engine and management interface.
- Investigating complex bugs in long-running simulations.
- Generating and reviewing deterministic regression scenarios.
- Independently reviewing code changes and integration risks.
- Assisting with development planning, progress tracking and technical documentation.
- Providing practical feedback on AI coding and agent workflows through ongoing development.

## Next steps

- Improve management navigation and information presentation.
- Refine negotiation, rotation and player development systems.
- Expand financial management and staff systems.
- Continue long-duration simulation, mobile usability and save compatibility validation.

## Project status and scope

This is an independent personal development project, not affiliated with, endorsed by or sponsored by any professional sports league or commercial game publisher.

The application source code, game data, save files, internal development records and private test deployments are intentionally not included in this public showcase. The portfolio describes development progress and technical validation without distributing the underlying application.
