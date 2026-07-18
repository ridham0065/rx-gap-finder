# Rx Gap Finder

A browser-based pharmacy analytics tool that identifies where insurance reimbursement falls below drug acquisition cost — and surfaces how the same NDC is paid differently across insurance plans.

## The Problem

While working as a Pharmacy Technician processing BestRX claims, I noticed that two therapeutically identical versions of Diclofenac Gel 1% — same drug, same strength, same indication — were reimbursed very differently by insurance plans. The Dr. Reddy's brand (NDC 43598-0977-10) was consistently reimbursed $6–$7 below acquisition cost on every claim across multiple plans, while the equivalent Arthritis Pain Relief Gel (NDC 00168-0366-42) carried a positive margin on every plan. The pharmacy had no systematic way to detect this. I built Rx Gap Finder to fix that.

## What It Does

- Ingests a BestRX claims export (.csv) directly in the browser
- Identifies every drug-plan combination where reimbursement falls below acquisition cost (underwater claims)
- Calculates monthly financial bleed, total net margin, and widest payer gap across all claims
- Visualizes reimbursement spread across insurance plans for the same NDC — making brand switching decisions immediately obvious
- Filters by plan, sorts by any column, and highlights all losing combinations in red
- Runs entirely in the browser — no data ever leaves the device (HIPAA-conscious design)

## Real Impact

Analysis of Diclofenac Gel 1% claims identified that the Dr. Reddy's brand was generating losses of $6.80–$7.20 per fill across Aetna, Navitus, and Medicare Part D — while the therapeutically equivalent alternative generated positive margins of $6.30–$9.50 per fill on the same plans. The pharmacy changed its stocking decision based on this analysis, eliminating an estimated $180–$420 in monthly losses from a single drug. The tool is designed to surface similar gaps across an entire formulary.

## Sample Data

A realistic sample export (`bestrx-sample-export.csv`) is included in this repository. It contains 29 claim lines across common drugs and plans — including the Diclofenac comparison that motivated this project. Load it into the tool to see the underwater detection and payer spread visualization in action.

Flags in the sample data:
- **Diclofenac Sodium Gel 1% (Dr. Reddys)** — underwater on Aetna, Navitus, and Medicare Part D
- **Arthritis Pain Relief Gel 1% (Diclofenac)** — same drug, positive margin on all three plans
- **Lidocaine 4% Topical Solution** — underwater on both Aetna and Navitus
- **Omeprazole DR 20mg** — underwater under Navitus
- **Metformin HCL 500mg** — widest payer spread ($0.95 Geisinger HP vs $4.00 cash)

## How to Use

1. Download `rx-gap-finder.html` and open it in any browser
2. Click **"Load BestRX export (.csv)"** to analyze real claims, or click **"Use sample data"** to explore immediately
3. If loading a real export, map your column headers to the required fields (NDC, drug name, plan, fills, reimbursement, acquisition cost)
4. Review the underwater claims table and payer spread section to identify stocking and negotiation opportunities

## Technical Details

Pure HTML, CSS, and JavaScript — no dependencies, no npm, no server, no installation required. Works offline. All data processing happens locally in the browser; no claims data is transmitted anywhere.

## Author

Ridham Patel · MS Health Informatics · University of Scranton  
[github.com/ridham0065](https://github.com/ridham0065) · [Hospital Readmission Risk Analysis](https://github.com/ridham0065/hospital-readmission-analysis)
