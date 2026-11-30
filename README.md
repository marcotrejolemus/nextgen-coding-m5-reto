# OpenHands SDK - Critical Technology Evaluation

## Academic Project

Tecnologico de Monterrey

Next-Gen Coding: Desarrollo de Software con IA Generativa

Module 5 - Emerging AI Technologies Evaluation

## Experimental Environment

- OpenHands SDK: 1.64.1
- Python: 3.13.18
- Provider: Cloudflare Workers AI
- Model: Llama 4 Scout 17B-16E Instruct
- Temperature: 0.0
- Environment: Google Colab CPU

## Experimental Scope

- Experiments: 5
- Documented executions: 18
- Planned executions: 15
- Complementary executions: 2
- Operational incidents: 1
- Technical findings: 24

## Key Results

- Planned artifact success:
  66.67%

- Planned functional success:
  60.00%

- Functionally evaluable success:
  58.82%

- End-to-end success:
  55.56%

- Error recovery success:
  0.00%

## Repository Structure

- experiments/: Original experimental artifacts.
- results/: Consolidated datasets and metrics.
- charts/: Experimental visualizations.
- reports/: Findings and technical summary.
- MANIFEST_SHA256.json: File integrity information.

## Recommended Reading Order

1. reports/EXPERIMENTAL_SUMMARY.md
2. results/experiment_summary.csv
3. charts/
4. reports/EXPERIMENTAL_FINDINGS.md
5. results/experimental_results.csv

## Adoption Recommendation

Conditional adoption with human-in-the-loop,
deterministic validation, bounded retries,
isolated execution and controlled orchestration.

## Methodological Limitations

- Small experimental sample.
- One model and inference provider.
- Descriptive rather than inferential statistics.
- Approximate token consumption.
- Monetary cost not independently verified.
- Manual audit of agent execution events.
- Root cause of tool calling anomalies not confirmed.
- Runtime reset caused loss of one historical workspace.
- One additional empty workspace is preserved separately.
- FINDING-001 to FINDING-005 use reconstructed titles.

## External Evidence

The original execution logs, screenshots and Colab
notebook are maintained separately as academic evidence.

They are not included automatically in this package.

## Security

No API credentials are intentionally included.
Review all evidence before publishing externally.

## Export

Generated UTC: 2026-11-30T06:55:01.743625+00:00
