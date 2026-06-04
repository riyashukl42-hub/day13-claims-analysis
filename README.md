# Day 13 — Insurance Claims & Denial Analysis

## Problem statement
Which payers, procedures and denial reasons are driving revenue loss —
and what is the financial recovery opportunity?

## Dataset
Synthetic healthcare claims dataset (50,000 claims)
Generated with realistic distributions based on industry benchmarks.
Real claims data is protected under HIPAA/GDPR — synthetic generation
is standard practice for portfolio and model development work.

## Key analyses
- Denial rate by payer — Medicaid and Aetna highest
- Denial reason code frequency — CO-50 and CO-11 dominant
- Claim amount distribution — approved vs denied
- Monthly denial trend — identifying deterioration patterns
- Anomaly detection using Z-score — 867 claims flagged

## Financial impact
- Total claims submitted: $186,685,700
- Total denied value: $20,395,109
- Overall denial rate: 11.4% — above 8% industry benchmark
- Net recovery opportunity via appeals: $6,995,563
- Anomalous claims under review: 867 claims worth $33,477,705
- Combined financial exposure: $54,172,814

## Recommendations
1. Prioritise Medicaid and Aetna for contract renegotiation
2. Pre-authorisation workflow for CO-50 denial-prone procedures
3. Coding accuracy training to reduce CO-11 denials
4. Automated anomaly flagging for Z-score > 3 claims
5. Appeal all CO-50 denials with strong documentation — 35% win rate

## Relevant to
IQVIA · Optum · Change Healthcare · NHS finance teams

## Tools
Python · Pandas · NumPy · Matplotlib · Plotly · SciPy · VS Code
