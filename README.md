# TERMINAL_SCIENCE-_BENCH
<div align="center">

![Terminal-Bench Science Tasks](assets/banner.svg)

[![Turing guidelines](https://img.shields.io/badge/Turing%20guidelines-v2.2-5eead4?style=flat-square)](#standards-and-quality-bar)
[![Tasks](https://img.shields.io/badge/tasks-11-818cf8?style=flat-square)](#task-catalogue)
[![Paper-based](https://img.shields.io/badge/built%20from%20papers-2-f59e0b?style=flat-square)](#from-paper-to-benchmark)
[![Live portfolio](https://img.shields.io/badge/live-portfolio-111827?style=flat-square)](https://ruparani777.github.io/terminal-bench-portfolio/)

</div>

---

## Overview

Each task drops a solver into a sandbox with a noisy, realistic electrical-engineering problem and checks the answer with an independent verifier. A task is only finished when it clears every validation gate **and** frontier models fail it at pass@1. A task the reference solver can solve is not necessarily hard. The pass@1 evaluation decides.

## At a glance

![Task status](assets/status.svg)

| Metric | Value |
|---|---|
| Tasks designed | 11 |
| Built from published papers | 2 |
| Solid (all gates, models fail pass@1) | 1 |
| Domains | Power systems, power electronics, signal integrity, energy, digital timing, measurement, communications, RF |

## Architecture

![Animated task pipeline](assets/pipeline.svg)

### System view

```mermaid
flowchart TB
    subgraph Authoring["Authoring layer"]
        P[Paper or engineering brief]
        G[Data generator<br/>hidden ground truth, noise model]
        R[Reference solver<br/>oracle]
        V[Verifier tests<br/>accuracy, coverage, determinism]
        P --> G
        G --> R
        G --> V
    end

    subgraph Package["Task package"]
        I[instruction.md]
        T[task.toml<br/>pinned versions, limits]
        D[data/]
        S[solution/]
        TS[tests/]
    end

    subgraph Gates["Validation gates"]
        S1[Static and metadata checks]
        S2[Auto review]
        S3[Oracle pass]
        S4[Cheat trials]
        S5[Pass@1 evaluation]
    end

    Authoring --> Package
    Package --> S1 --> S2 --> S3 --> S4 --> S5
    S5 -- "a model passes" --> Harden[Find loophole, harden]
    Harden --> G
    S5 -- "all models fail" --> Done[Task complete]
```

### Runtime design

The harness is designed so the two halves of each evaluation stay apart:

- **Solver side.** The model receives `instruction.md` and `data/`. The design keeps `tests/` and `solution/` out of its view.
- **Verifier side.** Runs after the solver finishes, with dependencies pinned in `task.toml`. It checks the output file, not the solver's reasoning.
- **Oracle independence.** The reference solver and the verifier are written separately, so a passing oracle does not prove the verifier is correct. Cheat trials test that.
- **Provenance.** Each data file has a recorded hash. A verifier that does not match its data is rejected before pass@1 runs.

## From paper to benchmark

Two tasks, ADC spectrum testing and faster-than-Nyquist capacity, were built this way.

```mermaid
flowchart LR
    A[Keyword search<br/>across candidate papers] --> B[Pick the paper<br/>with a testable method]
    B --> C[State the failure mechanism<br/>in one sentence]
    C --> D[Build a data generator<br/>with hidden ground truth]
    D --> E[Write an independent verifier<br/>and a reference solver]
    E --> F[Oracle passes all tests]
    F --> G[Cheat trials<br/>negative and positive controls]
    G --> H[Auto review<br/>clarity, validity, tests]
    H --> I[Pass@1 on frontier models]
    I --> J{Every model fails?}
    J -- no --> K[Find the loophole<br/>and harden]
    K --> D
    J -- yes --> L[Task complete]
```

1. **Literature scan.** Search candidate papers by keyword and look for a method that can be checked with a single numerical answer.
2. **Failure mechanism in one sentence.** Write the mistake a solver is likely to make before coding. If it can't be stated in one sentence, the task isn't ready.
3. **Hidden ground truth.** The generator keeps the true parameters hidden, so the solver must recover them from noisy measurements.
4. **Independent verifier.** The tests don't reuse the reference solver's code. Tolerances are calibrated against the oracle's error with a stated margin.
5. **Hardening loop.** When a model passes, find the loophole it used (a narrow feature between grid points, an unchecked boundary, a too-easy generator) and close it.

## Task catalogue

**Status key:** **Solid** passes all gates and frontier models fail pass@1 · **Hardening** passes most gates and is being tightened so every model fails · **Redesign** the current version lets models pass and is being rebuilt · **Planned** designed, not yet submitted.

| Task | Domain | Source | What it tests | Status |
|---|---|---|---|---|
| Double-circuit fault location | Power systems | Engineering model (no paper recorded) | Locating a fault from noisy two-end measurements | **Solid** |
| Vector fitting | Signal integrity | Engineering model (no paper recorded) | Stable, passive fit to noisy 4-port S-parameters | Hardening |
| AC optimal power flow | Power systems | Engineering model (no paper recorded) | AC-OPF under stated constraints | Hardening |
| Weak-grid VSC stability | Power electronics | Engineering model (no paper recorded) | Stability of a 41-state, 4-converter model | Redesign |
| State estimation: topology and bad data | Power systems | Engineering model (no paper recorded) | Joint topology-error and bad-data identification, IEEE 14-bus | Redesign |
| Solar radiation inverse | Energy | Engineering model (no paper recorded) | Predicting daily GHI at unseen stations | Hardening |
| Multi-corner STA | Digital timing | Engineering model (no paper recorded) | Setup/hold timing with NLDM, OCV, CPPR, and hold-fix ECO | Hardening |
| Generator sudden short circuit | Power systems | Engineering model (no paper recorded) | X″d, X′d, X″q, T″d, T′d from noisy records | Hardening |
| ADC spectrum testing | Measurement | Peng et al., *Sensors* 2022 | ADC spectral metrics under non-coherent sampling | Hardening |
| Faster-than-Nyquist capacity | Communications | Li et al., *IEEE Commun. Stds. Mag.* 2026 | Minimum Eb/N0 for target spectral efficiency, QPSK over FTN | Hardening |
| Wideband RF de-embedding and IMD | RF | Option A brief (no paper recorded) | TRL calibration, 50 Ω renormalisation, IMD3 estimation | Planned |

## Lessons from review

- **Tolerances need evidence.** A threshold set at about 1.1× the oracle error was rejected in review. Each limit now comes with a sensitivity sweep and a stated margin.
- **Verifiers must cover the solution space.** A dense frequency grid missed a narrow resonance between samples. The fix was to probe the neighbourhood of every in-band feature.
- **Data and tests must match.** One evaluation package didn't match the data the models were fit to, which made a valid model look wrong. Every package is now checked against its data hash.
- **Pass@1 is the real test.** Several tasks the oracle solved were still passed by a frontier model. Those were the most useful findings.

## Standards and quality bar

- **Turing trainer guidelines v2.2**: layout, metadata, and instruction format for every task.
- **Terminal-Bench-Science gates**: static checks, auto review, oracle, cheat trials, and pass@1, applied in that order.
- **Reproducibility**: dependency versions pinned in `task.toml`, deterministic test runs, and sensitivity sweeps for each tolerance.

<!-- TODO: list any other standards you have maintained, with the year and your role. -->

## Reproducing a task

```bash
cd tasks/<task-name>
pip install -r requirements.txt   # pinned versions in task.toml
pytest tests/ -q                  # deterministic: reruns give identical results
```

## Repository layout

```
terminal-bench-portfolio/
├── index.html            # portfolio page (GitHub Pages entry point)
├── .nojekyll             # serve files as-is on GitHub Pages
├── README.md
├── assets/
│   ├── style.css         # theme, layout, animations
│   ├── tasks.js          # single source of truth for the task catalogue
│   ├── app.js            # typed terminal, filters, modal, scroll reveals
│   ├── banner.svg        # animated header
│   ├── status.svg        # animated status bars
│   └── pipeline.svg      # animated architecture diagram
└── tasks/                # one folder per task (instruction, tests, solution)
```

### Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

### Publish on GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. The site appears at `https://ruparani777.github.io/terminal-bench-portfolio/`.

To change a task, edit `assets/tasks.js` only. The cards, stats, status bars and modals update from it.

## About me

I'm an AI/ML engineer with about three years of production experience in LLMs, RAG pipelines, multi-agent systems and evaluation. I'm also completing an M.Tech in VLSI/Electronics, which is where the electrical-engineering side of these tasks comes from.

- Portfolio: https://ruparani777.github.io/terminal-bench-portfolio/
- GitHub: [@Ruparani777](https://github.com/Ruparani777)
- LinkedIn: [thupakularuparani](https://linkedin.com/in/thupakularuparani)
- Email: Thupakularuparani17@gmail.com
