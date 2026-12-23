# How the ete-institute repositories fit together

ÉTÈ turns a written rule into geometry, checks every machine action against
it, signs every verdict, and argues from the records that the machine is safe
enough. Each repository does one step of that chain.

The repositories share **no code** today: none imports another. They connect
through **record formats**, so each can be tested, licensed and kept private
on its own. A format is the contract; the code on each side can change freely
as long as the format holds.

## The chain

```mermaid
flowchart LR
  subgraph Rules [1 · Rules]
    GV[ete-governance<br/>rule packs, compliance service]
  end
  subgraph Geometry [2 · Geometry]
    HS[ete-hyperbolic-scene<br/>scene hierarchy, exact queries]
    ND[ete-ndfield<br/>distance fields, joint space]
  end
  subgraph Check [3 · Check and record]
    CS[ete-core-stack<br/>guardrail, Lean spec, attestation, adapters]
  end
  subgraph Judge [4 · Judge]
    IN[ete-intent<br/>calibrated intent scores]
    SC[ete-safety-case<br/>failure probability, standards]
  end
  subgraph Show [5 · Show]
    SA[ete-spatial-audit<br/>site safety monitor, agent runs, 3D studio]
  end
  GV -- ete.rulepack --> CS
  HS -- which fields to evaluate --> ND
  ND -- clearances --> CS
  CS -- ete.commit/1 signed verdicts --> SA
  CS -- ete.evidence --> IN
  CS -- invariants, proofs --> SC
  ND -- emulation results --> SC
  IN -- ete.intent-space.v1 --> SA
  SA -- ete.witness.v1 receipts --> SC
```

| Step | Repository | One job | Formats in → out |
| --- | --- | --- | --- |
| 1 Rules | `ete-governance` | Turn a regulation into a versioned rule pack | clause text → `ete.rulepack` |
| 2 Geometry | `ete-hyperbolic-scene` | Organise the site as a hierarchy so only nearby parts are queried | scene → query plan |
| 2 Geometry | `ete-ndfield` | Signed distance to every limit, in the workspace and in joint space | rule pack + scene → clearances |
| 3 Check and record | `ete-core-stack` | Decide PASS / ESCALATE / BLOCK; sign and chain every verdict. Lean spec in `formal/`; adapters for GeoJSON, AIS, NODE ROS, IFC | clearances + telemetry → `ete.commit/1`, `ete.evidence` |
| 4 Judge | `ete-intent` | Was the outcome part of the agent's own plan, or an operator's? | `ete.evidence` → `ete.intent-space.v1` |
| 4 Judge | `ete-safety-case` | How likely the safety function is to fail, and which standards ask for what | proofs + emulation → safety case |
| 5 Show | `ete-spatial-audit` | [Live](https://ete-institute.github.io/ete-spatial-audit/): the site safety monitor (plain 2D, for operators), agent-run audits (NVIDIA NOCA logs) and the 3D research studio; one shared verdict engine; verify the receipts | all of the above → `ete.witness.v1` |

## Formats

| Format | Written by | Read by | Defined in |
| --- | --- | --- | --- |
| `ete.rulepack.v0` | ete-spatial-audit today; ete-governance next | ete-spatial-audit; ete-core-stack next | ete-spatial-audit `dist/` |
| `ete.commit/1` | ete-core-stack | ete-spatial-audit, any verifier | `ete-core-stack/ete_core/attest.py` |
| `ete.evidence.v1` | ete-spatial-audit today; ete-core-stack next | ete-intent | ete-spatial-audit `dist/` |
| `ete.intent-space.v1` | ete-intent | ete-spatial-audit | `ete-intent/intent/space.py` |
| `ete.witness.v1` | ete-spatial-audit | ete-safety-case, auditors | ete-spatial-audit `dist/` |
| `ete.agent-evidence.v1` | ete-spatial-audit (agent runs) | any verifier | ete-spatial-audit `dist/agent-run.js` |

Arrows in the chart show the intended flow; "next" in this table marks where a repository does not yet read or write the format. Next step: one `formats/` folder in this repository holding a JSON Schema per
format, with a test in each repository that its output validates.

## Everything else

| Repository | What it is | Where it belongs |
| --- | --- | --- |
| `ete-ml` | Notebooks and experiments | Research. Working code graduates into the chain above |
| `ete-agentic` | Agentic gateway: the model translates, the engine computes | Research, feeding `ete-core-stack` |
| `ete-spatial-governance-demo` | Early 3D governance prototype | Superseded by `ete-spatial-audit`; archive |
| `geometric-safety` | A bundled copy of ete-ndfield, ete-hyperbolic-scene and ete-safety-case | Duplicate; archive once nothing points to it |
| `etespatial` | etespatial.com | Public site |
| `main-web` | ete.institute | Public site |
| `geometrical-landscape` | Published research and visual work | Public |
| `ete-instrument` | The instrument page | Public site |
| `ete-incubator` | Fellowship programme (empty) | Public; fill or archive |
| `.github` | This map, profile, contributing and security policy | Organisation |

## Visibility: what the rules say and what is true today

Rule: core and product code is private; public repositories show results,
never the method's code.

| Repository | Should be | Is | Action |
| --- | --- | --- | --- |
| `ete-spatial-audit` | Private (product) | Public, with the audit core and intent code | Decide: keep public as a demo, or make private and publish only the built page |
| `etespatial` | Public | Public, but holds `audit/intent.js` | Remove method code from the site, or accept it as published |
| `ete-ml` | Private once core code moves | Public | Make private |
| `ete-governance` | Private | Public | Make private |
| `ete-agentic` | Private | Public | Make private |

## Rules

1. **Core and product are private.** Public repositories show results, never the method's code.
2. **Repositories connect through formats, not imports.** A change to a format gets a new version number.
3. **Data never sits next to code.** Repositories hold synthetic data, labelled as such.
4. **Every repository has** a one-line README, tests that run in CI, and a licence file.
5. **Main is protected.** Changes arrive by pull request with one review and green CI. Releases are tagged per evaluation (`eval-<client>-<n>`) so a signed record can name the exact code that produced it.
6. **Credit and consent.** Advisors' and partners' names stay out of code until agreed.

## Who owns what (to confirm)

| Area | Owner |
| --- | --- |
| Rules, judgment, thesis | Yidi |
| Geometry, check and record | Mihai, *publius |
| Studio and servers | César |
| Public sites | Sergio |
