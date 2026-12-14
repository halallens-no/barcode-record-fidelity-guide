# Barcode record fidelity: a practical audit guide

**Audience:** product-data maintainers, barcode-scanner developers, and researchers
**Purpose:** explain how to measure whether a product record's ingredient list matches its source evidence.

## What this measures

Record fidelity compares a stored ingredient list with the ingredient information visible in its source evidence. It is a data-quality measure. It does not measure scanner accuracy, halal status, certification, or the quality of a religious ruling.

The worked example below summarizes HalalLens's published audit of 755 community-seeded barcode records. The cohort was selected, not randomly sampled, and the snapshot was taken on 5 October 2026. See the [full audit and its method](https://halallens.no/en/blog/halal-product-data-quality-audit-755-barcode-records-2026).

## Worked example: keep the measures separate

Ingredient-list comparison in the audit:

| Comparison outcome | Records | Share of 755 |
| --- | ---: | ---: |
| Match | 43 | 5.7% |
| Mismatch | 604 | 80.0% |
| Uncertain | 108 | 14.3% |
| **Total** | **755** | **100.0%** |

Final handling state, reported separately:

| Final state | Records | Share of 755 |
| --- | ---: | ---: |
| Validated | 38 | 5.0% |
| Corrected | 12 | 1.6% |
| Held | 705 | 93.4% |
| **Total** | **755** | **100.0%** |

Comparison outcomes and final states answer different questions. Do not add categories across the two tables or interpret one as a halal verdict. The published audit defines the cohort and the categories.

```python
cohort_size = 755
comparison = {"match": 43, "mismatch": 604, "uncertain": 108}
final_state = {"validated": 38, "corrected": 12, "held": 705}

assert sum(comparison.values()) == cohort_size
assert sum(final_state.values()) == cohort_size

for label, count in comparison.items():
    print(f"{label}: {count / cohort_size:.1%}")
```

Expected comparison shares, rounded to one decimal place: match 5.7%, mismatch 80.0%, uncertain 14.3%.

## A repeatable audit method

1. Define the question and cohort before reviewing records. Record selection dates, inclusion rules, and exclusions; say whether the cohort is representative.
2. Freeze the source evidence and stored record as of a stated snapshot date. Keep provenance internally so a reviewer can reproduce the comparison.
3. Compare ingredient-list fidelity independently from product identity, halal status, certification, and workflow state.
4. Publish category definitions before counting. Include an uncertain or unreviewable outcome where the evidence does not support a reliable decision.
5. Report comparison outcomes separately from later actions and final states. Define whether categories are mutually exclusive and show the denominator.
6. Reconcile every count to the cohort total; publish the snapshot date, method, limitations, and correction policy with the results.

## Privacy and release boundary

This guide uses aggregate counts from the linked public audit. It contains no barcode numbers, product-level rows, source photos, OCR text, hashes, user or device identifiers, or private payloads. Keep those fields out of a public evaluation release unless their rights, privacy, and security have been separately reviewed.

## Limits

These results describe the selected 755-record cohort and the audit's stated process. They are not a population estimate, a measure of scanner performance, a certification audit, or evidence that a product is halal or haram. Human review and source evidence can still be incomplete or ambiguous.

## Further reading

- [HalalLens product-data quality audit](https://halallens.no/en/blog/halal-product-data-quality-audit-755-barcode-records-2026)
- [HalalLens scanner](https://app.halallens.no/?utm_source=github&utm_medium=referral)

The scanner link is contextual: it lets readers see the product flow discussed here. It is not an endorsement of the audit method or a claim that the audit validates scanner performance.

## License and attribution

Attribute the aggregate example to the linked HalalLens audit if reusing it. The original text and code in this guide are available under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The license does not cover external links or source material, including the audit's underlying evidence.
