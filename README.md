# Data Lineage and Issue-Management Control Monitor

A governance control monitor over a simulated dataset inventory: data ownership, lineage documentation, metadata completeness, control testing freshness and open-issue ageing, ranked into a remediation queue.

**Data:** labelled simulated data generated in `analysis.py` (seed 42); no real company or client data.

## Method
Generated 240 labelled simulated datasets across six domains. Flagged governance gaps and stale controls (>180 days), scored risk from criticality, gaps, staleness and open issues, and summarised by domain. Concepts map to data governance practice; no Collibra or other governance tool is claimed.

## Findings
- 43.8% of 240 simulated datasets have an ownership, lineage or metadata gap; among Critical datasets it is 46.6%.
- 59.6% of controls were last tested over 180 days ago.
- Worst domain by gap rate: Risk at 58.6%; a ranked 30-dataset queue focuses remediation where criticality and gaps overlap.

## Limitations
Simulated inventory and illustrative scoring; production monitoring needs the real metadata catalogue, control library and issue workflow.

## How to run
```bash
pip install pandas numpy scipy
python3 analysis.py
```
Outputs are written to `outputs/` and source extracts to `data/`.

## Action and impact
Finding: 43.8% of 240 simulated datasets had an ownership, lineage or metadata gap, worst in Risk at 58.6%. Action: risk-ranked 30-dataset queue sequenced first, assign owners, document lineage/metadata, retest stale controls. Impact: fixing that queue alone cuts the gap rate to 31.7%, critical-dataset gaps to 26.0%, and stale controls to 47.9%. Simulated data, projected closure.
