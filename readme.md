# MedTech Early Signals & Data Confidence Workbench

An interactive Product Management prototype designed to solve commercial AI alert fatigue in MedTech sales intelligence.

**Live Demo:** https://www.google.com/search?q=https://medtech-early-signals-demo.ritasslouro.workers.dev  
**Author:** [Rita Louro Carvalho](https://www.linkedin.com/in/ritasemedolouro)

## The Product Problem

Medical device sales teams rely on claims, referral, and site-of-care data to spot physician activity shifts early. When an AI signal feed surfaces raw alerts without explaining underlying data coverage or claims recency lag, reps hit false positives and stop trusting the tool.

This prototype demonstrates how product guardrails turn raw physician activity signals into a high-trust territory workflow.

## Key Capabilities

* **Minimum Data-Confidence Floor (60% to 95%):** Lets commercial ops or reps tune the confidence threshold so noisy claims-lag artifacts are suppressed before reaching the field
* **Signal Explainability & Data Health Strip:** Pairs every alert with explicit Claims Coverage %, NPI Affiliation verification status, and Data Recency lag
* **6-Quarter Procedure Volume Trend:** Visualizes quarterly procedure trajectories (Q3 25 through Q4 26) to validate whether a spike reflects sustained adoption or a one-off anomaly
* **Closed-Loop Rep Triage:** Captures rep actions (**Add to Territory Action Plan** vs. **Dismiss as Noise**) and updates territory opportunity and rep action-rate KPIs in real time
* **Live Signal Simulation:** Generates new synthetic procedure-spike and site-of-care alerts to test triage behavior under realistic incoming volume
* **Embedded PM Brief Modal:** Summarizes the product thesis, data-empathy guardrails, and adoption metrics directly inside the workbench

## Tech Stack

* Single-file static web app (`index.html`) using HTML5, Tailwind CSS, Chart.js, and Lucide Icons
* Zero backend dependencies and zero external database calls
* Deployed via GitHub and [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)

## Deployment (Cloudflare Workers)

1. Place `index.html` and `wrangler.jsonc` at the repository root
2. Configure `wrangler.jsonc`:
```json
{
  "name": "medtech-early-signals-demo",
  "compatibility_date": "2026-12-01",
  "assets": {
    "directory": "."
  }
}
```
3. Connect the repository in Cloudflare Workers & Pages and set the deploy command to:
```bash
npx wrangler deploy --assets .
```

## Data Notice

All physician names, sites of care, CPT codes, opportunity estimates, and quarterly procedure counts in this prototype are synthetic demonstration data created for product portfolio illustration.

## Related Portfolio Prototypes

* [Business Systems Triage Console](https://www.google.com/search?q=https://github.com/ritasslouro/business-systems-triage-console)
* [Student Referral Intake Demo](https://www.google.com/search?q=https://github.com/ritasslouro/student-referral-intake-demo)