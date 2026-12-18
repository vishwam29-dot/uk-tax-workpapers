# AI-Assisted UK Corporate Tax (CT600) Workflow Playbook

**Author:** Vishwa Muthuraman  
**Purpose:** Standard operating playbook demonstrating responsible, human-in-the-loop AI usage for UK Corporate Tax (CT600) research, review, and coaching workflows.  
**Alignment:** HMRC Internal Manuals (`BIM`, `CA`, `CTM`) | FY 2025/26 Rules  

---

## 1. The 4-Step Human-in-the-Loop Workflow

| Step | Stage | Action | Control / Gate |
| :--- | :--- | :--- | :--- |
| **1** | **Anonymize First (Data Gate)** | Strip company names, UTRs, VAT numbers, and client identifiers. Replace with neutral placeholders (`[Client A]`, `[Entity X]`). | Zero PII or unredacted client PDFs entered into public AI tools. |
| **2** | **Structured Research & Drafting** | Query specific HMRC manuals (`BIM` for business income, `CA` for capital allowances, `CTM` for corporation tax) and request draft issue memos. | Prompt must instruct AI to cite HMRC references and flag missing facts. |
| **3** | **Exception & Add-Back Triage** | Use AI/Copilot to classify trial balance expense descriptions into: *Likely Allowable*, *Likely Disallowable*, or *Needs Review*. | All mixed accounts (e.g., entertaining, legal fees) flagged for manual voucher check. |
| **4** | **Human Sign-Off & Audit Trail** | Senior Associate reviews every citation against `gov.uk`, confirms tax rates/thresholds, and completes workpaper tie-outs. | `£0.00` variance check to statutory accounts PBT before manager review. |

---

## 2. Copy-Paste Prompt Templates (CT600-Specific)

### A. HMRC Technical Research Memo
> *"You are assisting a UK corporate tax team reviewing a CT600 computation for FY 2025/26. For **[Client A]**, summarize the UK corporation tax treatment of **[insert expense/income item, e.g., unpaid director bonus accrued at year-end]** under relevant HMRC manuals (e.g., `BIM`, `CTM`, or `CA`). Present the answer as: (1) Short Conclusion, (2) Statutory / HMRC Basis, (3) Key Facts Required to Confirm, and (4) Potential Review Risk. Flag any uncertainty instead of guessing."*

### B. Trial Balance Disallowance Screening
> *"Review the anonymized trial balance expense list below for a UK trading company. Classify each line item into one of three buckets: **Likely Allowable**, **Likely Disallowable (Add-Back)**, or **Requires Supporting Invoice Check**. Pay specific attention to client vs. staff entertaining (under the £150/head annual event rule), depreciation, fines/penalties, and capital vs. revenue repairs. Output as a clean 4-column table."*

### C. Junior Preparer Review Note Polisher
> *"Rewrite the rough review note below into clear, constructive coaching feedback from a Senior Associate to a junior preparer. Keep it brief, reference the exact schedule/rule, and explain what to check next without sounding harsh:*  
> *Rough note: `[insert rough finding, e.g., 'Entertaining looks wrong, mixed staff and client items']`"*

---

## 3. Red-Line Guardrails ("Never Use AI For")

* **Confidentiality:** Never upload unredacted client financial statements, UTRs, bank details, payroll/NIC data, or privileged tax advice into public/external AI models.
* **Tax Rates & Thresholds:** Never rely on an AI-generated tax rate, marginal relief threshold, or statutory deadline without verifying directly on `gov.uk` / HMRC manuals.
* **Final Sign-Off:** Never submit a CT600 return, tax computation, or client-facing technical memo without independent Senior Associate / Manager review and supporting working papers.