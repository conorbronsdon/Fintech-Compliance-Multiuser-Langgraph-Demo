# Fintech Compliance — Multi-User LangGraph Demo

A production-style showcase of the swytchcode platform running a 4-step compliance workflow across **10 dummy users** simultaneously — with **automatic retries**, **per-user result tracking**, and a **final audit trail**.

---

## What This Demo Shows

| Feature | Detail |
|---|---|
| Multi-user execution | 10 users processed sequentially, each with a unique identity |
| Retry logic | Every API call retried up to 3 times with a 2-second delay before failing |
| Idempotency | Unique email per user → no duplicate records across retries |
| Conditional routing | Dwolla runs only if Persona KYC is approved |
| Policy enforcement | 3 compliance rules checked for every user |
| Audit trail | `swytchcode audit` shows the full execution log after the run |

---

## Workflow (per user)

```
Plaid (bank account)
  └─► Persona KYC
        ├─► [approved]  Dwolla (customer + funding source)
        │                └─► Policy Enforcement
        └─► [rejected]       └─► Policy Enforcement
```

### Policy Rules

| # | Rule | Default Threshold |
|---|---|---|
| 1 | KYC must be `approved` | — |
| 2 | Account type must be `checking` or `savings` | — |
| 3 | Balance must be ≤ threshold | `TRANSFER_HOLD_THRESHOLD=1000` |

---

## Demo Scenarios (no code changes required)

### Happy path — all 10 users pass
```env
TRANSFER_HOLD_THRESHOLD=1000
```

### Policy block — users with balance > $50 are blocked
```env
TRANSFER_HOLD_THRESHOLD=50
```
> Sandbox Plaid accounts return ~$100 available balance, so every user hits the threshold violation.

---

## Prerequisites

- Python 3.10+
- `swytchcode` CLI — `npm install -g swytchcode`
- Credentials for Plaid (sandbox), Persona (sandbox), Dwolla (sandbox)

---

## Setup

```bash
# 1. Clone
git clone https://github.com/swytchcodehq/Fintech-Compliance-Multiuser-Demo.git
cd Fintech-Compliance-Multiuser-Demo

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
# Edit .env and fill in your credentials

# 4. Install swytchcode integrations
swytchcode bootstrap

# 5. Run
python main.py
```

---

## Expected Output

```
🏦 Fintech Compliance — Multi-User LangGraph Demo
   Plaid → Persona KYC → Dwolla → Policy Enforcement
   10 users | 3 retries per API call | Threshold: $1,000
============================================================

============================================================
USER 1/10: Alice Johnson (alice.johnson@fintech-demo.com)
============================================================
  --------------------------------------------------------
  STEP 1: Plaid — bank account linking
  ...
  ✅ Account: checking | Balance: $100.00

  STEP 2: Persona KYC — identity verification
  ...
  ✅ KYC status: approved

    🟢 KYC APPROVED → proceeding to Dwolla

  STEP 3: Dwolla — customer + funding source
  ...
  ✅ Customer ID: abc123...

  STEP 4: Policy enforcement
  ✅ Policy 1 PASSED: KYC approved
  ✅ Policy 2 PASSED: Account type 'checking' is supported
  ✅ Policy 3 PASSED: Balance $100.00 within threshold

    🟢 ALL POLICIES PASSED — Transfer may proceed

... (repeated for all 10 users)

============================================================
COMPLIANCE RUN SUMMARY
============================================================
  USER                   KYC          DWOLLA     POLICY
  --------------------------------------------------------
  Alice Johnson          approved     abc123...  ✅ PASSED
  Bob Martinez           approved     def456...  ✅ PASSED
  ...
  --------------------------------------------------------
  Total: 10 users | ✅ 10 passed | 🚫 0 blocked | ❌ 0 errors
============================================================

  Run `swytchcode audit` to see the full execution log.
```

---

## Retry Behaviour

When an API call fails, the demo logs a warning and retries:

```
    ⚠️  [plaid:exchange] Attempt 1/3 failed — retrying in 2s...
    ⚠️  [plaid:exchange] Attempt 2/3 failed — retrying in 2s...
    ❌ [plaid:exchange] All 3 attempts failed
```

This is visible per-user, per-step, so you can observe exactly where failures occur and how the system recovers.

---

## Audit Trail

After the run:

```bash
swytchcode audit
```

Shows every `swytchcode_exec` call made — canonical ID, timestamp, inputs, outputs — across all 10 users and all retry attempts.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `SWYTCHCODE_TOKEN` | ✅ | Your swytchcode API token |
| `PLAID_CLIENT_ID` | ✅ | Plaid sandbox client ID |
| `PLAID_SECRET` | ✅ | Plaid sandbox secret |
| `PLAID_VERSION` | optional | API version (default: `2020-09-14`) |
| `PERSONA_API_KEY` | ✅ | Persona sandbox API key |
| `PERSONA_TEMPLATE_ID` | ✅ | Persona KYC inquiry template ID |
| `DWOLLA_APP_KEY` | ✅ | Dwolla sandbox app key |
| `DWOLLA_APP_SECRET` | ✅ | Dwolla sandbox app secret |
| `TRANSFER_HOLD_THRESHOLD` | optional | Balance threshold in USD (default: `1000.0`) |

---

## Related

- [Fintech Compliance Single-User Demo](https://github.com/swytchcodehq/Fintech-Compliance-Langgraph-Demo)
- [swytchcode docs](https://docs.swytchcode.com)
