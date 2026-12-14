<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/groundlens-dev/groundlens/main/docs/assets/groundlens-light.png">
  <img src="https://raw.githubusercontent.com/groundlens-dev/groundlens/main/docs/assets/groundlens_header.png" alt="GroundLens" width="640">
</picture>

# Deterministic Verification Engine

[![PyPI](https://img.shields.io/pypi/v/groundlens?color=226592)](https://pypi.org/project/groundlens/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/groundlens-dev/groundlens/badge)](https://scorecard.dev/viewer/?uri=github.com/groundlens-dev/groundlens)
[![SLSA](https://slsa.dev/images/gh-badge-level3.svg)](https://slsa.dev)

<br>

<p align="center"><b>Guardrails for AI-generated answers</b></p>
<p align="center">Check figures, dates and structured fields against sources. Apply your policy and keep signed evidence for AI assurance and governance.</p>

<table align="center">
  <tr><th>77%</th><th>10.6 ms</th><th>0 tokens</th></tr>
  <tr><td>Incorrect answers flagged</td><td>Median latency</td><td>LLM usage per check</td></tr>
</table>
<p align="center"><sub><a href="#measured-on">FinQA · GroundLens 6.0.5</a> · 189 answers · 17 of 22 incorrect answers flagged for review or rejected. Verification only.</sub></p>

<p align="center"><a href="#verify-a-record">Try a ticket</a> · <a href="https://github.com/groundlens-dev/groundlens/blob/main/BENCHMARKS.md">7.0 evaluation</a></p>


## Why Groundlens

LLM answers now carry figures that organisations act on: amounts, rates,
dates, limits. The tools around them grew in three directions: evaluation
before release, observability in production, and filters on what goes in and
out. None of them answers the question asked when a decision is challenged:
was this answer checked, how, under which rule, and can you prove it?

GroundLens answers it for every answer. The checks are exact, so the same
answer gets the same result on any machine. The policy that decides is a file
you own. The record of each decision is signed, chained to the one before,
and checkable by anyone without our software.

<br>

## How it works

- **A check produces evidence, not truth.** Your policy decides what it means.
- **Exact first.** No model where arithmetic will do. A model, if you add one, can escalate an answer, never pass it.
- **Nothing that failed can pass.** A check that could not run, or a record that could not be stored, is never a PASS.
- **Runs where you run.** In your process, with no network, no account and no access to your models or prompts.
- **Open, so it can be trusted.** A record is only evidence if anyone can inspect the code that writes and verifies it.

<br>

## Project content

| | |
|---|---|
| **[groundlens](https://github.com/groundlens-dev/groundlens)** | The package and the engine. Start here: `pip install groundlens` |
| **[Documentation](https://groundlens.readthedocs.io)** | Guides, policies, integrations and the full reference |
| **[groundlens.dev](https://groundlens.dev)** | What it does, what it catches, and how it compares with other tools |
| **MCP registry** | `io.github.groundlens-dev/groundlens`, for agents that check their own answers |

<br>

## Open source, and beyond

The engine, the checks, the policies, the connectors, the command line and
the MCP server are Apache-2.0, and will stay so. For teams that need more:
measurement on your own data, evidence packages for procurement and
conformity files, maintained policies and regulatory mappings, and private
deployment. Write to javier@groundlens.dev.

<br>

<div align="center">
<sub>Copyright GroundLens 2026</sub>
</div>
