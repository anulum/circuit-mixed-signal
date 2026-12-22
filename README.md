<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-MIXED-SIGNAL — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-mixed-signal_header.png" width="1280" alt="Circuit Mixed-Signal: Boundary models and co-simulation integration for continuous and discrete participants">
</p>

# Circuit Mixed-Signal

[![Repository correctness](https://github.com/anulum/circuit-mixed-signal/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-mixed-signal/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-mixed-signal)](https://api.reuse.software/info/github.com/anulum/circuit-mixed-signal)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17587/badge)](https://www.bestpractices.dev/projects/17587)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24984780.svg)](https://doi.org/10.5281/zenodo.24984780)

Circuit Mixed-Signal is being built to coordinate coupled digital, analogue and electro-optic co-simulation through Circuit Flow — verifying compositional assume-guarantee boundary contracts, calibrated behavioural macromodel error bounds, multi-rail power ramp sequencing, phase-locked-loop lock qualification and synchronous reset release ordering — completely deterministically without AI. This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed mixed-signal co-simulation runner, macromodel calibrator, sequencing checker or qualified record schema.

Circuit Mixed-Signal is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

**What does not exist yet:**

- a coupled co-simulation coordinator or macromodel calibration checker;
- a registered runtime record schema;
- a qualified mixed-signal interface model.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Coupled operation | Co-simulation specification binding digital, analogue, electro-optic and chiplet boundary views, multi-rail `dv/dt` supply ramp schedules, PLL lock-detect rules and reset release ordering |
| Coupled result | Cross-domain timing, voltage, quantisation/threshold and sequencing waveforms, macromodel error-propagation bounds and seam-obligation verdicts |

**Static imports:** Circuit Core, Circuit Technology and Circuit Flow.

**Records read without importing domain code:**

| Source | Records consumed |
|---|---|
| Circuit Core, Circuit Technology and Circuit Flow | entity references, design views, operation profiles, system budgets, technology profiles and run plans |
| Circuit Digital | digital operations and formal/synthesis results |
| Circuit Analog | analogue studies and post-extraction results |
| Circuit Photonics | electro-optic photonic results |
| Circuit Assembly | chiplet and 3D stack interface specifications |

**Capability registration and handoffs:** Registers the mixed-signal tool-profile manifest with Circuit Core and delivers coupled results to Circuit Physical, Circuit Acceptance, Circuit Lab and Spike Encoder Characteriser.

**Explicit non-claims and operating boundaries:**

- It imports Circuit Core, Circuit Technology and Circuit Flow only — never importing Circuit Digital, Circuit Analog or Circuit Photonics code directly.
- Every coupled verification run works deterministically without machine learning.
- Uncalibrated real-number behavioural models cannot stand for transistor-level physics at sign-off.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future domain artefact will carry the platform's common provenance envelope, its source and environment digests, its confidentiality compartment and its explicit verification boundary. None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a performed simulation, hardware measurement or sign-off verdict.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-11-22. Requests for permission: contact the
rightsholder through the contact listed in this repository.
