<div align="center">

# Ctrl<span>+</span>AI

**Pre-contract document risk check for jeonse leases on multi-unit housing**

A licensed real estate agent uploads three documents (property registry, building register, lease contract)<br/>
and gets back the risk signals, with the reasons and where in the documents they came from.

[Live demo](https://upstageproject.vercel.app) · Daegu·Ulsan·Gyeongbuk x Upstage 2026 Hackathon · Built with Upstage Studio

</div>

> **What is jeonse?** A Korean lease where the tenant pays a large lump-sum deposit (often 50–80% of the home's value) instead of monthly rent, and gets it back at the end. If the landlord can't return it, the tenant can lose most of their savings.

---

## Why we built this

- Multi-unit housing (*dasedae*) is the **#1 housing type in jeonse fraud cases (28.8%)**.
- 91% of the damage comes from two patterns: simultaneous purchase-and-lease / no-capital gap investing (48%) and excessive senior liens (43%).
- Under Article 25 of the Licensed Real Estate Agents Act, agents must check and explain the property's rights to the tenant. If they don't and the tenant suffers a loss, Article 30 can make them liable.

Today that check still means matching values across three documents by hand.

```
Registry, section B: mortgage          ₩120M
Lease contract: deposit                ₩140M   · special clause "no senior liens"
Building register: official price      ₩200M

Within the limit?    ₩140M + ₩120M = ₩260M  vs  ₩200M × 126% = ₩252M  → over
Is the clause true?  "no senior liens"  vs  mortgage on the registry  → conflict
```

## How it decides

We turned the order an agent already checks things in into a workflow.

| What the agent used to do | Workflow step |
|---|---|
| Receive the documents and confirm all three are there | Read (OCR) → classify into 3 types → document check |
| Check owner, trust, and seizures on the registry | Extract registry values |
| Add the mortgage to the deposit | Amount and date calculations |
| Check use, violations, and official price on the building register | Extract building register values |
| Cross-check names, unit number, and special clauses with the contract | Cross-document comparison |
| Explain what's wrong | Verdict + fixed reason text |

For each fraud pattern, we asked what trace it leaves in the documents and turned that into **15 checks** (6 review, 6 danger, 3 caution).

| Fraud pattern | Trace in the documents | Check |
|---|---|---|
| Simultaneous purchase-and-lease / gap investing | Leased out right after purchase | Within 90 days of ownership transfer → caution |
| Excessive senior liens | Mortgage + deposit exceeds the home's value | Over official price × 126% → danger |
| Trust fraud / unauthorized lease | Trust registration, owner ≠ landlord | Trust registration, owner mismatch → danger |
| Contract deception | Special clause contradicts the registry | Clause vs. mortgage conflict → danger |
| Other | Seizure, provisional seizure, unit mismatch, illegal building, etc. | Danger / caution checks |

Verdicts are evaluated in the order **needs review → danger → caution → safe**, and the first one that fires wins.

> 126% follows the HUG jeonse guarantee formula (140% of official price × 90% loan-to-value). The 90-day, 7-day, and 0.8 confidence thresholds are values our team proposed.

## Designing for trust

**A false "safe" is the most expensive mistake.** When the workflow can't be sure, it doesn't guess. It hands the case back to a person.

- A document is missing, unreadable, or the registry was issued more than 7 days before the contract date → `needs review`
- Even with danger signals present, if the registry is outdated, it says `needs review` instead of danger or safe

**Rules make the verdict. The model only picks from fixed values.**

| Problem | Fix |
|---|---|
| Date differences were miscalculated | Instead of counting days, compute "the date N days before the contract date" and compare |
| Large amounts were unstable | Convert to units of ₩10,000 before calculating |
| Reasons were written freely | Choose only from predefined reason text |
| The final verdict wavered | Fix the verdict for each branch in advance |

## Results

We deliberately built **edge cases**: exactly 126%, registry viewed exactly 7 days before, ownership transferred exactly 90 days before, a cancelled mortgage.

| Verdict | Matched |
|---|---|
| danger | 3 / 3 |
| caution | 3 / 3 |
| safe | 4 / 4 |
| needs review | 5 / 5 |
| **Total** | **15 / 15** |

On an earlier dataset the edge cases (126%, 7 days) failed. After the fixes above, accuracy went from **12/14 to 14/14**.

## Structure

```
index.html · app.js · style.css   Upload screen; shows the verdict and its sources (document field + page)
api/workflow.mjs                  Vercel serverless function (max 300s)
lib/evaluate.mjs                  Calls the Upstage API and parses the result
server.mjs                        Local dev server
```

- The file is uploaded to Upstage, the workflow runs, and the server waits for the result.
- Long jobs can run asynchronously (`Prefer: respond-async`). The server returns the job ID together with an **HMAC-signed token**, so knowing a job ID alone isn't enough to read someone else's result.
- Each reason comes back with the document field and page number it was based on.

## Run locally

Requires Node.js 20.12+ (uses `process.loadEnvFile`).

```bash
echo "UPSTAGE_API_KEY=your_key" > .env
node server.mjs
# http://127.0.0.1:8317
```

## Limitations

`safe` means "no risk signals within what these three documents can show." It doesn't see documents outside that set, such as tax payment certificates, fixed-date records, or resident registration checks. The agent makes the call; the workflow does the cross-checking.

## Team Ctrl+AI

Naeun Cho · Kyeongho Jeon · Yugyeom Shin · Jaeyong Ahn
