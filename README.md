# Demon's Protection
**Demon's Financial Security Protocol (DFSP)**

User-controlled cross-bank withdrawal permission firewall with on-device biometric signing, exact-amount dynamic linking, dual-office recovery, and a money-trail tracer.

© 2026 Dipak Bhausaheb Sonawane. All rights reserved.  
Published publicly to establish prior art, architectural attribution, and timestamped ownership.

## 1. The Problem
Single-bank fraud rules struggle against modern banking cyberattacks:
* **Cross-bank blind spots:** One operator can drain linked accounts across multiple banks in the same minute.
* **₹1 Swap / Parameter Tampering:** A small verification approval gets swapped for a much larger payout after approval.
* **Backend & vendor bypasses:** Breached middleware or admin portals bypass user-app OTP checks.
* **Slow recovery:** Stolen money splits across mule accounts and converts to cash before manual freezes catch up.

## 2. Core Architecture

### Part 1: The Permission Firewall (Prevents Theft)
* **On-Device Biometrics (Zero Bank Storage):** Fingerprint/face stays inside the holder's device Secure Enclave/TEE. Banks store only the public key—never raw biometric data.
* **Scoped Permissions ("App Store" Model):** Unknown devices have zero withdrawal access by default. Owners grant explicit limits (who, which bank, amount cap, channel, time window).
* **Exact-Amount Dynamic Linking:** Every withdrawal locks `source + exact_recipient + exact_amount + timestamp + nonce` into a single signed hash verified inside a fail-closed HSM gate. Even a ₹1 change breaks the signature.
* **Dual-Office In-Person Recovery:** Walk into any participating branch once. Recovery requires 2-of-2 cryptographic sign-offs (local witnessing branch + main/home office), followed by a 24–48 hour cooling-off period and loud alerts to old channels.
* **Cross-Bank Kill Switch:** One tap revokes a device or permission across every linked bank.

### Part 2: The History Checker & Reader (Traces Funds)
* Tracks append-only cross-bank hops (`Account A → Account B → Account C → Cash/ATM`).
* Uses proportional taint tracking to isolate suspicious funds mixed with clean money.
* Flags suspicious accounts for **compliance review** (keeping tracing separate from automated account freezing to protect innocent recipients).

## 3. Status
* **Version:** v1.1 (Public architectural specification & simulated interactive prototype)
* **Author:** Dipak Bhausaheb Sonawane (`dipak2309`)
* **Disclaimer:** The interactive prototype uses fictional bank accounts, simulated balances, and client-side simulated HSM logic. No real bank APIs or hardware HSMs are connected.

## 4. v1.1 Verification & Test Results

*Note: All tests below are conducted against the simulated browser-based prototype (`index.html`).*

| Test ID | Scenario | Expected Behavior | Prototype Status | Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | Unauthorized Withdrawal (unregistered device / revoked key) | Permission engine rejects the withdrawal request before settlement | Pass (Simulated) | Enforced in client-side JS; requires backend HSM in production |
| **T2** | Simulated Bank-Side Bypass / ₹1 → ₹3,00,000 Swap | Fail-closed gate rejects mismatched or unsigned payload | Pass (Simulated) | Assumes strict cryptographic binding at bank settlement rail |
| **T3** | Clean vs. Tainted Money Tracing | Forward hop trace flags suspicious hops for **compliance review** without auto-freezing innocent mixed accounts | Pass (Simulated) | Requires authorized cross-bank ledger sharing in real deployment |

## 5. The 20-Point Threat Model

1. Stolen / lost primary device
2. Physical or biometric coercion (forced thumb/face unlock → mitigated by duress PIN)
3. Malware / fake overlay / remote-access APKs on the owner's phone
4. Private-key loss (broken/wiped phone)
5. Fallback & recovery abuse (SIM swap, leaked IDs, fake video KYC)
6. Insider collusion (corrupt branch clerk or support agent → mitigated by 2-of-2 dual-office sign-off)
7. Cross-bank blind spots & sync lag (simultaneous drains across Bank A, B, C)
8. Backend / vendor API bypass (attacking middleware instead of the user app)
9. ₹1 swap / parameter tampering (TOCTOU) (swapping amount or recipient after approval)
10. Mule accounts & money mixing (combining stolen funds with clean salary/business money)
11. Fast cash-out & crypto off-ramps (ATM withdrawals before manual freezes land)
12. Slow-drip theft (staying quietly inside small approved daily limits)
13. Social engineering / real-time scam calls (tricking the owner into signing willingly)
14. Joint accounts & shared family/accountant access (preventing false alarms while isolating blame)
15. Offline / degraded outage mode (DDoS attacks trying to force banks into opening up security)
16. Dispute accountability (proving key use vs. voluntary human consent)
17. Biometric database breach (prevented by keeping raw biometrics on-device)
18. Sensor spoofing & deepfakes (fake prints or injected virtual cameras)
19. Accessibility & injury lockouts (worn fingerprints, elderly/disabled/overseas holders)
20. Unnoticed permission sprawl (old forgotten devices keeping active access)
