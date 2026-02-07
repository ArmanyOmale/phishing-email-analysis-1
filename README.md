
# Phishing Email Analysis Report

## Incident: Suspicious Microsoft Account Verification Email

---

### 1. Email Overview

A suspicious email was received claiming to be from Microsoft Security Team requesting urgent password verification due to unusual login activity.

- **Sender Address:** security-alert@micros0ft-support.com
- **Subject Line:** URGENT: Verify Your Account Immediately
- **Received Time:** 18 January 2026 – 09:14 UTC
- **Attachment:** None
- **Link Included:** Yes

---

### 2. Indicators of Phishing

- Sender domain contains a typo ("micros0ft" instead of "microsoft").
- Urgent language designed to create panic.
- Generic greeting ("Dear User").
- Hyperlink redirects to non-Microsoft domain.
- Email not digitally signed.

---

### 3. Link Analysis

The embedded hyperlink directs to:

http://account-verification-secure-login.com

This domain:
- Is not owned by Microsoft.
- Uses HTTP (not HTTPS).
- Appears recently registered.

---

### 4. Risk Assessment

| Category   | Assessment |
|------------|------------|
| Likelihood | High |
| Impact     | High (Credential Theft) |
| Status     | Malicious |

---

### 5. Recommended Actions

1. Do not click the link.
2. Report email to security team.
3. Block sender domain.
4. Educate employees on phishing awareness.
5. Enable multi-factor authentication.

---

### 6. Lessons Learned

- Always verify sender domains carefully.
- Urgency is a common phishing tactic.
- Users must avoid clicking unverified links.
- Security awareness training reduces risk.
