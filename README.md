# AI-Assisted Discharge Planning: Business Transformation Proposal

An enterprise AI transformation proposal and executive board pitch for a mid-size NHS acute hospital trust. It recommends an AI decision-support service that flags patients at high risk of emergency readmission at discharge and books their follow-up by clinical priority rather than first come, first served.

**Capstone for:** Level 4 Skills Bootcamp, *Applied AI for Business Transformation* (course AAI4BZYNY, Exercise 8.3.2)

## Certification

Completed the **Level 4 Skills Bootcamp: Applied AI for Business Transformation**, delivered by Primed Talent and commissioned by York and North Yorkshire Combined Authority. Certificate dated 20 October 2026. See [`Certficate/`](Certficate/).

**Thank you to Primed Talent** and York and North Yorkshire Combined Authority for the training, support and opportunity that made this capstone project possible.

## The proposal in brief

- **Problem:** about 11.4% of patients with diabetes are readmitted as an emergency within 30 days of discharge. Follow-up is booked in arrival order, so only 25% of the highest-risk patients were seen within 7 days in a simulated clinic at 80% of demand.
- **Solution:**
  1. A machine-learning model scores 30-day readmission risk at discharge and shows the top three reasons.
  2. A rules framework converts the score and the patient's conditions into a P1 to P4 follow-up priority.
  3. A scheduler books appointments by priority and deadline.
  4. A Power BI dashboard shows risk lists, waiting times and model quality.
- **Human in the loop:** the consultant decides discharge readiness and a clinician confirms every follow-up priority.
- **Business case (expected, 3 years at 8%):** £350,000 investment, NPV of £101,000, ROI of 18%, about 317 readmissions avoided and about 1,400 bed days released, with a stop-or-go pilot gate at month 7.
- **Evidence:** a Python prototype trained on 99,340 de-identified hospital encounters (a public diabetes hospital dataset used as a stand-in for Trust data). ROC-AUC 0.67; the top 10% of ranked patients were readmitted 26% of the time against 11% overall.

## Repository structure

| Folder | Contents |
|---|---|
| `Capstone Project/` | The full proposal (PDF) |
| `Presentation/` | 10-slide executive board presentation (PowerPoint) |
| `NHS data from kaggle/` | Public hospital dataset used for the prototype |
| `Requirement/` | Capstone brief |
| `Certficate/` | Course completion certificate |

## What the proposal covers

1. Business context and problem analysis
2. Discovery and requirements analysis
3. AI solution architecture and data strategy
4. Governance, data protection and risk control (UK GDPR DPIA, DCB0129 and DCB0160, 5x5 risk register)
5. Financial business case and benefits realisation
6. Implementation roadmap and change plan
7. Conclusion, recommendation and appendices

## Limitations

The prototype uses public data as a stand-in. Before any real use it would need retraining and clinical validation on Trust data, and it performs poorly for patients aged 90 and over. This is a coursework case study, not a clinical product.

## Open to discussion

This is an open-source project. If the NHS, a hospital trust or any health-sector team would like to discuss the approach, the data strategy or the business case, I am happy to talk. Please open an issue or discussion on this repository.

## Author

Nagesha Kantharajapura Somashekara, Digital Business Analyst
