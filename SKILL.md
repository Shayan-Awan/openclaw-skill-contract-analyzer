---
name: contract-analyzer
description: "Analyze contracts and agreements for risks, obligations, and key terms. Use when a user wants to review a contract, check an agreement, mentions 'contract review,' 'analyze this contract,' 'NDA review,' 'service agreement,' 'lease review,' 'employment contract,' or asks 'is this contract fair.' Flags risks, extracts key dates, and produces structured summaries. Not legal advice."
---

# Contract Analyzer

Analyze contracts and produce structured summaries with risk flags.

**Always include this disclaimer:**
> *This analysis is for informational purposes only and does not constitute legal advice. Consult a qualified attorney before signing.*

## Workflow

### 1. Receive Contract

User pastes contract text or key sections. Identify the type:
- Service agreement
- NDA / confidentiality
- Employment contract
- Lease / rental agreement
- Freelance / consulting agreement
- SaaS / subscription terms
- Partnership agreement
- Vendor agreement
- Other

Ask: Which party is the user? Any specific concerns?

### 2. Extract Key Information

**Parties & Basics:** Names, effective date, duration, governing law

**Financial Terms:** Payment amounts, schedule, late penalties, price changes

**Obligations:** What each party must do, timelines, performance standards

**Key Dates:** Start, end, renewal, notice periods, milestones

**Termination:** For cause vs. convenience, notice required, penalties, auto-renewal

**Liability:** Caps, indemnification, insurance, warranties, force majeure

**IP:** Ownership, assignment, licenses, pre-existing IP carve-outs

**Restrictive Covenants:** Non-compete, non-solicitation, confidentiality scope and duration

### 3. Flag Risks

| Flag | Severity | Details |
|------|----------|---------|
| Unlimited liability | High | [Explanation] |
| One-sided indemnification | High | [Explanation] |
| Broad non-compete | High | [Explanation] |
| Auto-renewal, short opt-out | Medium | [Explanation] |
| Vague scope of work | Medium | [Explanation] |
| IP assignment of pre-existing work | High | [Explanation] |
| Unfavorable payment terms | Medium | [Explanation] |
| Missing termination for convenience | Medium | [Explanation] |

### 4. Output

```
## Contract Analysis

⚠️ *Not legal advice. Consult an attorney.*

### Summary
[2-3 sentence plain-English overview]

### Key Terms
| Term | Details |
|------|---------|
| Duration | [X] |
| Value | [X] |
| Payment | [X] |
| Termination Notice | [X] |
| Governing Law | [X] |

### Risk Flags
[Table from Step 3]

### Missing Protections
- [What should be there but isn't]

### Recommended Actions
1. [Negotiate X]
2. [Clarify Y]
3. [Add Z clause]

### Questions to Ask Before Signing
1. [Question]
2. [Question]
```

### 5. Follow-Up

Offer to:
- Explain any clause in plain language
- Draft counter-proposal language for flagged items
- Compare terms against industry standards
