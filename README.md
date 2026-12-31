# Demon's Protection

**User-controlled cross-bank withdrawal permission firewall with on-device biometric signing, exact-amount dynamic linking, dual-office recovery, and an automated money-trail tracer.**

© 2026 Dipak Bhausaheb Sonawane. All rights reserved.  
*Published publicly to establish prior art, architectural attribution, and timestamped ownership.*

---

## 1. The Problem
Single-bank fraud rules struggle against modern banking cyberattacks:
- **Cross-bank blind spots:** One operator can drain linked accounts across multiple banks in the same minute.
- **₹1 Swap / Parameter Tampering:** A small verification approval gets swapped for a much larger payout after approval.
- **Backend & vendor bypasses:** Breached middleware or admin portals bypass user-app OTP checks.
- **Slow recovery:** Stolen money splits across mule accounts and converts to cash before manual freezes catch up.

---

## 2. Core Architecture

### Part 1: The Permission Firewall (Prevents Theft)
1. **On-Device Biometrics (Zero Bank Storage):** Fingerprint/face stays 100% inside the holder's device Secure Enclave/TEE. Banks store only the **public key**—never raw biometric data.
2. **Scoped Permissions ("App Store" Model):** Unknown devices have zero withdrawal access by default. Owners grant explicit limits (who, which bank, amount cap, channel, time window).
3. **Exact-Amount Dynamic Linking:** Every withdrawal locks `source + exact_recipient + exact_amount + timestamp + nonce` into a single signed hash verified inside a **fail-closed HSM gate**. Even a ₹1 change breaks the signature.
4. **Dual-Office In-Person Recovery:** Walk into *any* participating branch once. Recovery requires **2-of-2 cryptographic sign-offs** (local witnessing branch + main/home office), followed by a 24–48 hour cooling-off period and loud alerts to old channels.
5. **Cross-Bank Kill Switch:** One tap revokes a device or permission across every linked bank.

### Part 2: The History Checker & Reader (Recovers Money)
- Tracks append-only cross-bank hops (`Account A → Account B → Account C → Cash/ATM`).
- Uses proportional taint tracking to isolate stolen funds mixed with clean money.
- Pinpoints exact mule accounts still holding funds for immediate auto-lien freezes.

---

## 3. Status
- **Phase:** Public architectural specification & interactive prototype.
- **Author:** Dipak Bhausaheb Sonawane (`dipak2309`)

​1. Stolen / lost primary device
​2. Physical or biometric coercion (forced thumb/face unlock → mitigated by duress PIN)
​3. Malware / fake overlay / remote-access APKs on the owner's phone
​4. Private-key loss (broken/wiped phone)
​5. Fallback & recovery abuse (SIM swap, leaked Aadhaar/PAN, fake video KYC)
​6. Insider collusion (corrupt branch clerk or support agent → mitigated by 2-of-2 dual-office sign-off)
​7. Cross-bank blind spots & sync lag (simultaneous drains across Bank A, B, C)
​8. Backend / vendor API bypass (attacking middleware instead of the user app)
​9. ₹1 swap / parameter tampering (TOCTOU) (swapping amount or recipient after approval)
​10. Mule accounts & money mixing (combining stolen funds with clean salary/business money)
​11. Fast cash-out & crypto off-ramps (ATM withdrawals before manual freezes land)
​12. Slow-drip theft (staying quietly inside small approved daily limits)
​13. Social engineering / real-time scam calls (tricking the owner into signing willingly)
​14. Joint accounts & shared family/accountant access (preventing false alarms while isolating blame)
​15. Offline / degraded outage mode (DDoS attacks trying to force banks into opening up security)
​16. Dispute accountability (proving key use vs. voluntary human consent)
​17. Biometric database breach (prevented by keeping raw biometrics 100% on-device)
​18. Sensor spoofing & deepfakes (fake prints or injected virtual cameras)
​19. Accessibility & injury lockouts (worn fingerprints, elderly/disabled/overseas holders)
​20. Unnoticed permission sprawl (old forgotten devices keeping active access)
