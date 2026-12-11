# Quality Assurance

## Verification layers

Structural validation checks whether documentation conforms to expected organization and consistency requirements. Targeted semantic review considers the meaning and implications of relevant changes. Human acceptance is a separate decision about whether the reviewed scope is satisfactory.

These layers are complementary. Structural success alone does not establish semantic correctness, and neither replaces the owner's approval. Checks that were not executed should not be reported as successful.

## Existing private automation

| Metric | Underlying private project |
| --- | ---: |
| Python validation and test files | 2 |
| Physical source lines | 756 |
| Non-empty source lines | 717 |
| Unicode characters | 57,211 |

Physical source lines include comments and blanks. The tools support documentation quality; they are not gameplay code. The executable validator and tests remain private. This overview reports their measured size, not a fresh run or exhaustive certification.

## Related public documentation

- [Validate Docs.Py](../../scripts/validate-docs.py.md)
- [Test Validate Docs.Py](../../scripts/test_validate_docs.py.md)
- [Showcase home](../../README.md)
