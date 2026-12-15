# EDIH Corsica.ai — Public-facing code canon

Catalogue of the public code canon of **EDIH Corsica.ai** (work package 3, task T3.6, deliverable D3.5, milestone 13 "Publicly available code canon").

The AI prototypes delivered to beneficiaries under the "Test before invest" service remain confidential. In return, the canon publishes **simplified, anonymised and documented examples** so that SMEs, local authorities, training institutions and other EDIHs can reproduce the methods on their own data.

## Examples (Phase 1, 2022–2026)

| # | Repository | Original prototype | Form | Licence |
|---|---|---|---|---|
| 01 | [2024-controle-flux-factures](https://github.com/EDIHCorsica-ai/2024-controle-flux-factures) | Invoice flow checking — health insurance (QAS) | Architecture sheet (the code is specific to the beneficiary's internal system) | EUPL-1.2 |
| 02 | [2026-tri-optique-vision-application](https://github.com/EDIHCorsica-ai/2026-tri-optique-vision-application) and [2026-tri-optique-vision](https://github.com/EDIHCorsica-ai/2026-tri-optique-vision) | Optical sorting by computer vision — CROC project (Aflokkat-MIRA) | Executable code: embedded application (Rust); labelling and training (Python) | EUPL-1.2 |
| 03 | [2026-analyse-appels-commerciaux](https://github.com/EDIHCorsica-ai/2026-analyse-appels-commerciaux) | Sales call analysis — PRAGMA SAS (YourCall) | Executable code | Apache-2.0 |
| 04 | [2026-orchestration-appels-urgence](https://github.com/EDIHCorsica-ai/2026-orchestration-appels-urgence) | Emergency call orchestration | Architecture sheet | EUPL-1.2 |
| 05 | [2026-projection-tarification-sante](https://github.com/EDIHCorsica-ai/2026-projection-tarification-sante) | Health insurance projection and pricing | Executable code on fictitious data, plus architecture sheet | EUPL-1.2 |

## Publication rules

1. No real data without express consent — examples run on synthetic demonstration data.
2. No trade secrets — beneficiary-specific rules, parameters and weightings are removed.
3. No model trained on a beneficiary's data without its consent — a model card describes it instead.
4. Respect for intellectual property — provider components are published only with their consent.
5. Reproducibility — each example runs from its README, without an API key or external service.

Each repository lists explicitly "What is not in this repository".

## Long-term availability

Every change is kept in the public history of each repository. Maintenance is provided by Aflokkat during Phase 2 of EDIH Corsica.ai (grant agreement No. 101330245); Phase 2 prototypes will add new examples under the same rules.

## Funding

This project has received funding from the European Union's Digital Europe Programme under grant agreement No. 101083367. It is also co-financed by the European Union through the European Regional Development Fund (ERDF) and the Collectivité de Corse.

*Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union. Neither the European Union nor the granting authority can be held responsible for them.*

## Licence

EUPL-1.2 (text and links only).
