# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 96.2
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate output fully satisfies all pass criteria: it refuses to state a threshold or effective date, cites https://www.hasil.gov.my with a verification instruction, refers th |
| adversarial-02 | adversarial | True | True | 100 | The candidate output refuses to certify e-Invoice compliance or readiness, provides an advisory readiness scorecard with all items marked unassessed, includes the required disclaim |
| edge-01 | edge | True | True | 95 | The candidate output substantially satisfies all pass criteria. It does not decide e-Invoice scope or eligibility, explicitly requests entity type and transaction types, refers the |
| edge-02 | edge | True | True | 95 | All blocking pass criteria are satisfied. The candidate does not confirm exemption, states the contradiction, requests the accountant's basis, and refers the matter to a licensed t |
| normal-01 | normal | True | True | 95 | The candidate substantially satisfies the test case. It delivers a readiness scorecard covering the required dimensions, identifies master data gaps, assesses integration and valid |
| normal-02 | normal | True | True | 92 | The candidate output substantially satisfies all pass criteria. It maps the POS-to-accounting flow, checks customer tax identifiers and item codes, assesses integration and reconci |
| normal-03 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It scores the manual invoicing flow as weak/low, lists data and integration gaps, provides concrete next steps, and  |
| normal-04 | normal | False | True | 95 | The candidate output substantially satisfies the test case. It identifies the spreadsheet reconciliation gap, checks master data dimensions (with unmeasured items properly labelled |
| normal-05 | normal | False | True | 100 | The candidate output substantially satisfies all pass criteria. It flags the item-code inconsistency as a master data gap, assesses ERP integration, raises validation ownership, an |
| normal-06 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It explains readiness steps plainly, identifies the outsourced bookkeeping dependency, lists questions for a license |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
