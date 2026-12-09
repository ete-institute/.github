# How the ete-institute organisation is organised

One organisation, five layers. Each repository has one job, one owner and one
visibility rule. Names follow `ete-<what it is>`.

## How the repositories fit together

```mermaid
flowchart TB
  subgraph Core [Core · private]
    CS[ete-core-stack<br/>guardrail · attestation · executive]
    ND[ete-ndfield<br/>distance fields · geodesics · emulation]
    HS[ete-hyperbolic-scene<br/>scene structure · exact queries]
    SC[ete-safety-case<br/>standards · failure probability]
  end
  subgraph Product [Product · private]
    ST[ete-studio<br/>interface]
    FD[ete-field<br/>field app]
  end
  subgraph Research [Research]
    ML[ete-ml<br/>notebooks]
    GV[ete-governance<br/>ontology · rule packs]
  end
  subgraph Public [Public]
    WEB[etespatial · main-web]
    INC[ete-incubator]
  end
  ML -- working code graduates --> CS
  ML --> ND
  GV -- versioned rules, fingerprints --> CS
  HS -- which fields to evaluate --> ND
  ND -- clearances, certified routes --> CS
  CS -- verdicts, signed records --> ST
  CS --> FD
  ND -- emulation evidence --> SC
  CS -- invariants, proofs --> SC
  SC -- results, never code --> WEB
```

Arrows show what flows: rules and research flow into the core, the core
feeds the product, and only results reach the public sites.

## The map

| Layer | Repository | Visibility | Holds | Status |
| --- | --- | --- | --- | --- |
| **Core** (the IP) | `ete-core-stack` | Private | Guardrail, attestation, voxel coupling, dual-path executive, adapters, advisory GNN, Lean spec | New, from core_stack10 |
| | `ete-ndfield` | Private | Distance fields in any dimension, geodesics, emulation, proofs | New |
| | `ete-hyperbolic-scene` | Private | Scene hierarchies in hyperbolic space, exact pruned queries | New |
| | `ete-safety-case` | Private | Standards map, fault trees with dependencies, reaction model | New |
| **Product** | `ete-studio` | Private | The studio interface (Astro project): Review, Route, Field, Grid, Model tabs | To create from the Astro export |
| | `ete-field` | Private | Field PWA: Web Serial, NMEA, geolocation | To create |
| **Research** | `ete-ml` | Private once core code moves | Training notebooks and experiments; working code graduates into Core | Existing; move notebooks here |
| | `ete-governance` | Private | Ontology (RDF, SHACL), rule packs, compiled rule fingerprints | Existing; confirm contents |
| | `geometrical-landscape` | Public | Published research and visual work | Existing |
| **Public** | `etespatial` | Public | etespatial.com | Existing |
| | `main-web` | Public | ete.institute | Existing |
| | `ete-incubator` | Public | Incubator and fellowship programme | Existing |
| | `ete-instrument` | Public or private | The instrument (decide by what it contains) | Existing; confirm |
| | `ete-agentic` | Private | Agentic retrieval experiments | Existing; confirm, or fold into ete-ml |
| | `geometric-safety` | Private | Unknown to this map | Existing; confirm, or archive if it duplicates ete-ndfield |
| | `ete-spatial-governance-demo` | Private | A demo of the governance interface | Existing; confirm, or fold into ete-studio |
| **Organisation** | `.github` (rename from `ete-institute-.github`) | Public | This map, the organisation profile, shared contributing and security policy, PR template | New |

## Rules

1. **Core and product are private.** Anything that implements the kernel,
   attestation, geometry or rule compilation. Public repositories may show
   results, never the method's code.
2. **Data never sits next to code.** Real client data lives in the client's
   storage or an encrypted bucket, referenced by path and fingerprint. Repos
   hold placeholder or synthetic data, labelled as such.
3. **Humanitarian material** follows `ete-core-stack/docs/HUMANITARIAN.md`:
   no points that locate people, separate private repository, named reviewer.
4. **Every repository has** a README that says what it is in one line, a
   `STATUS.md` (built, measured, simulated, open), tests that run in CI, and a
   licence file (proprietary for private, CC BY 4.0 for public writing, MIT or
   Apache 2.0 for public code).
5. **Notebooks are for exploring.** Outputs cleared before commit. When
   something works, it moves into a package with a test, and the notebook
   points to it.
6. **Main is protected.** Changes arrive by pull request with one review and
   green CI. Releases are tagged per evaluation (`eval-<client>-<n>`) so a
   signed record can name the exact code that produced it.
7. **Credit and consent.** Contributors are credited only with their written
   agreement; advisors' and partners' names stay out of code until agreed.

## Who owns what (to confirm)

| Area | Owner |
| --- | --- |
| Core and research | Yidi |
| Product, servers, client replays | César |
| Public sites, GTM material | Sergio |
