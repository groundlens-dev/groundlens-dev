<!-- mcp-name: io.github.groundlens-dev/groundlens -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/groundlens-light.png">
  <img src="assets/groundlens_header.png" alt="GroundLens" width="640">
</picture>

# Deterministic Verification Engine

<a href="https://pypi.org/project/groundlens/"><img src="https://img.shields.io/pypi/v/groundlens?color=226592" alt="PyPI"></a>
<a href="https://github.com/groundlens-dev/groundlens/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0"></a>
<a href="https://scorecard.dev/viewer/?uri=github.com/groundlens-dev/groundlens"><img src="https://api.securityscorecards.dev/projects/github.com/groundlens-dev/groundlens/badge" alt="OpenSSF Scorecard"></a>
<a href="https://slsa.dev"><img src="https://slsa.dev/images/gh-badge-level3.svg" alt="SLSA 3"></a>

</div>

<br>

<p align="center"><b>Guardrails for AI-generated answers</b></p>
<p align="center">Check figures, dates and structured fields against sources. Apply your policy and keep signed evidence for AI assurance and governance.</p>

<table align="center">
  <tr><th>77%</th><th>10.6 ms</th><th>0 tokens</th></tr>
  <tr><td>Incorrect answers flagged</td><td>Median latency</td><td>LLM usage per check</td></tr>
</table>
<p align="center"><sub><a href="https://github.com/groundlens-dev/groundlens/blob/main/BENCHMARK.md">FinQA · GroundLens 6.0.5</a> · 189 answers · 17 of 22 incorrect answers flagged for review or rejected. Verification only.</sub></p>

## Why GroundLens

```yaml
id: credit_desk
version: 1.0.0
extends: eu_ai_act_high_risk_v1
verifiers:
  forbidden: []          # allow llm_judge.*
judge:
  required: true         # no judge, or a judge that fails: REVIEW
  contradicted: REVIEW   # or FAIL
  unsupported: REVIEW
```

**The judge can escalate, never pass.** It labels each sentence `supported`, `unsupported`, `contradicted` or `uncertain`. `supported` resolves nothing on its own, so a judge that is wrong, or that a passage has talked into agreeing, cannot let through an answer the exact checks fail. A timeout, an error or a malformed reply is `REVIEW`.

**You see exactly what it is sent.** One prompt per answer, from a fixed template (`groundlens.judge/1`): what PASS means for you, the scope, the question, the answer and every passage with its provenance. Passages sit between markers they cannot contain, so text inside them is data, not instructions. `groundlens judge show-template` prints the exact prompt before anything is sent anywhere.

**The record keeps the trail.** The template id, the hash of the prompt, the model the provider says answered and the hash of its reply, with each sentence's label, the passages it cited and its one-line reason. In Langfuse the judge appears as a `generation`, next to your own model calls.

<br>

## Architecture

GroundLens splits verification into five parts that never mix: **claims**, **verifiers**, **evidence**, **policy** and **record**.

1. The answer is cut into **claims**: each figure and each sentence, with its character offsets.
2. **Verifiers** examine each claim against the passages and return evidence (`supported`, `contradicted`, `unsupported`), never a verdict. The shipped ones are exact: numeric (exact fractions, locales, units, recomputed sums and ratios), scope, intent, and your rules. The judge, if you connect one, is the model you already use, asked through a fixed template.
3. The **evidence graph** keeps what each verifier said about each claim, and where they disagree.
4. The **policy**, a YAML file you own, turns evidence into a decision: `PASS`, `REVIEW` or `FAIL`, with reasons.
5. The **record** holds the input hash, the evidence, the policy hash and the decision, chained to the previous record and signed. It is stored before `check` returns; observers are told after.

The engine is Rust, shipped as a Python wheel (abi3, Python 3.10+), with a standalone `glv` binary that checks records without Python. It runs in your process: no server, no network, no runtime dependencies. From Rust, `cargo add groundlens`; for the binary, `cargo install groundlens-cli`.

<br>

## Parameters 

| Parameter of `Verifier` | Options |
|---|---|
| `policy` | `groundlens_default_v1` (default), `groundlens_fields_v1`, `eu_ai_act_high_risk_v1`, or your own YAML |
| `signer` | `local_key` (development), `aws_kms`, `azure_key_vault`, `pkcs11` |
| `sink` | `jsonl`, `s3_object_lock`, `azure_blob`, `postgres` |
| `judge` | `openai_compatible` (OpenAI, vLLM, Ollama…), `azure_openai`, `bedrock`; optional |
| `observers` | `integrations.langfuse`, `integrations.otel`, or your own |
| `locale`, `rounding` | how numbers are read and compared |

| Parameter of `check` | |
|---|---|
| `answer`, `passages` | required; passages as strings or `(id, text, provenance)` |
| `question` | enables the intent check: the answer gives the kind and unit asked for |
| `scope` | what the request is about (`{"entity": "ACME"}`): a figure from another entity fails |
| `risk_class` | a class your policy can send to human review whatever the checks say |

<br>

## Policy

The checks produce evidence. The policy decides what that evidence means for you: what fails, what goes to a person, and what PASS allows. It is a short YAML file that you own and version with your code. The same answer under two policies can get two different decisions, and both are correct; that difference is your risk appetite, written down.

Three policies ship with GroundLens:

| Policy | For |
|---|---|
| `groundlens_default_v1` (default) | any application. A contradicted figure or a figure from outside the scope fails; an answer of the wrong kind or unit goes to review. No model decides. |
| `groundlens_fields_v1` | JSON records. Check named fields, dates and opening hours. Send gaps in record coverage to review. |
| `eu_ai_act_high_risk_v1` | systems under Annex III of the EU AI Act. The same rules, with each decision mapped to Art. 15(1) accuracy, Art. 14(4)(a) human oversight and Art. 12(1) record keeping. |

### Write your own policy

Extend a shipped policy and write only what differs:

```yaml
id: credit_desk
version: 1.2.0
extends: eu_ai_act_high_risk_v1
pass_means: "may be shown to the analyst as a summary of the filing"
locale: es-ES                     # how the documents write numbers: 1.234,56
rounding: half_even               # how a recomputed figure may round
scope:
  required: [entity]              # every request must name the borrower
  missing_scope: REVIEW           # or FAIL; never PASS
risk_classes:
  default: credit_information
  mandatory_review: [credit_limit_change]   # always seen by a person
```

```python
verifier = gl.Verifier("policies/credit_desk.yaml")
verifier.check(answer=a, passages=p, scope={"entity": "Talleres Norte"}, risk_class="credit_limit_change")
```

| Key | What it sets |
|---|---|
| `extends` | a shipped policy to start from. Maps merge key by key, lists replace. Your policy must set its own `id` and `version`. |
| `pass_means` | what PASS allows in your application, in one sentence. A verifier's PASS is not a decision to publish; this says which one it is. |
| `locale`, `rounding` | how figures are read and compared: `half_up`, `half_even` or `within_last_digit`. Written here, they win over the request. |
| `scope` | the keys every request must carry, and what a missing one gets. |
| `risk_classes` | classes that always go to review. A class the policy does not list is an error, so a typo cannot route around review. |
| `verifiers` | which checks are `required`, `recommended`, `optional`, `fallback` or `forbidden`. |
| `decision` | which verifiers can fail an answer, which send it to review, and what unresolved or conflicting claims get. |
| `judge` | whether a judge is required and what its labels may do. See [LLM-as-a-judge](#llm-as-a-judge). |
| `regulatory_mapping` | which control and article each decision evidences, in your own control ids. |

Unknown keys are errors, not ignored: a misspelt rule never silently does nothing.

### Failure is not a PASS

| Situation | Decision |
|---|---|
| a figure contradicts the passages, under the rounding rule | FAIL |
| a figure comes only from a passage outside the scope | FAIL |
| a required scope key is missing | REVIEW (or FAIL, if the policy says so) |
| a risk class that requires review | REVIEW, whatever the checks say |
| a check could not run, or the judge timed out or failed | REVIEW |
| the record cannot be stored | an exception, and no decision |

The final decision is the worst outcome of all checks.

### Check your policy

```bash
groundlens policy lint policies/credit_desk.yaml                # errors before you deploy
groundlens policy show --resolved policies/credit_desk.yaml     # every default filled in
```

The hash of the resolved policy goes into every record it decides, so each decision can be traced to the exact rules that produced it.

Before you change a policy,you have to measure it:

- `groundlens measure` estimates the share of wrong answers among those that passed, from a small sample your team labels without seeing the verdicts, with a 95 % confidence interval, per risk class, and the cost per decision.
- `groundlens replay` runs past traffic under the new policy and lists the decisions that would change.

Both reports are signed. Full reference: [Writing policies](https://groundlens.readthedocs.io/en/latest/guides/writing-policies.html).

<br>

## Security

GroundLens sits on the path between a model and a decision, and its records are meant to be evidence. Both make it a target: an attacker may try to get a wrong answer through, or to alter the trail afterwards.

| Threat | Control |
|---|---|
| A wrong answer passes | Exact checks with no model in the default path; errors and timeouts are `REVIEW`, never `PASS`; no stored record, no decision |
| Instructions hidden in passages steer the judge | Passages are delimited data in a fixed, versioned template; the judge can only escalate; adversarial tests |
| A record is edited, deleted or reordered | SHA-256 content hash, hash chain, signature; `groundlens record verify` checks offline with the public key alone |
| The signing key leaks | Keys stay in AWS KMS, Azure Key Vault or a PKCS#11 HSM (ECDSA P-256); GroundLens never holds them |
| Two writers fork a chain | Conditional writes in every sink; a lost race is retried, never overwritten |
| Data leaves through the verifier | No network code in the engine (`cargo-deny` bans HTTP and TLS crates); other systems are reached only through clients you pass in |
| Hostile input exhausts the parser | Bounded numeral grammar against regular-expression DoS; fuzzing of every parser |
| A tampered release | Pinned and hashed CI dependencies, SLSA Build Level 3 provenance, signed release binaries, OpenSSF Scorecard |

Report vulnerabilities privately through [GitHub security advisories](https://github.com/groundlens-dev/groundlens/security/advisories/new). See [SECURITY.md](SECURITY.md).

<br>

## Contributing

If GroundLens got one of your answers wrong, that case is the most valuable contribution there is. Checks, connectors and documentation are welcome too; [CONTRIBUTING.md](CONTRIBUTING.md) explains how to start.

<br>

## Open source

Apache-2.0, all of it: engine, checks, policies, connectors, command line and MCP server. Verification evidence has to be checkable by anyone, without our software or our permission, and that only holds if the verifier is open. 

<br>

## Contact

You can contact the developer at javier@groundlens.dev

<br>

<a id="measured-on"></a>
<sub>1. GroundLens 6.0.5, default policy, no judge. **Financial answers:** 189 real answers by Claude Haiku from a RAG over FinQA 10-K pages (e5 embeddings, top 4 passages), on multi-step questions never used while developing GroundLens. Each answer labelled twice by a language model (Claude Opus 5.5, `claude-opus-5-5`) against fixed written criteria, blind to GroundLens, with a third pass on the 3 disagreements; labels were frozen before GroundLens ran. 22 answers were wrong (1 in 9): 17 got FAIL or REVIEW (77 %, 95 % CI 57–90 %). Of the 129 answers that passed, 5 were wrong (3.9 %, 95 % CI 1.7–8.8 %). The price: 60 of 189 answers (32 %) went to FAIL or REVIEW, including 38 of 110 correct ones. Median 10.6 ms per check in a fresh process. **Public claims:** LLM-AggreFact test split (29,320 claim–document pairs from 11 sets, human labels), never used while developing GroundLens. Of the 1,616 unsupported claims that contain a number, 796 got FAIL or REVIEW (49 %, 95 % CI 47–52 %); among the claims with a number that passed, 16.3 % were unsupported, against 25.4 % before the check. Claims without a number all passed: GroundLens caught none of their errors. Median 4.0 ms per check. All results, including the sets where it does not help, in [BENCHMARK.md](BENCHMARK.md).</sub>

<div align="center">

<sub>Copyright GroundLens 2026</sub>

</div>
