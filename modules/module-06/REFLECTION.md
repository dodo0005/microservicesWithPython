# Module 6 — Reflection

**Team name**: _______________
**Branch**: `module-06/<team-name>`
**Submitted**: before Module 7 lesson

---

Answer the three questions below. There are no right or wrong answers — we are looking for your reasoning, not a textbook definition. A few honest sentences are worth more than a long generic paragraph.

---

## 1. The "why"

The gateway now validates every JWT before forwarding a request. Individual services no longer need to check identity themselves.

**What does centralising authentication at the gateway buy you?** What would the alternative look like — if every service validated tokens on its own?

Think about what happens when you need to rotate the secret key, or add a new service to the system.

> *Your answer:
Centralising authentication at the gateway means every request is validated in one place, so services don’t duplicate logic or depend on auth code. It makes the system easier to maintain: rotating the secret key or changing token rules only affects the gateway instead of every service. Adding a new service becomes simpler because it just trusts the gateway instead of implementing JWT validation itself.
If every service validated tokens independently, you’d get duplicated security logic, higher risk of inconsistencies, and harder secret rotation across the system.*

---

## 2. Your choice

When activity-service calls user-service internally, it uses a Machine-to-Machine (M2M) token — not a user's token.

**Why can't it just reuse the user's token that arrived in the original request?**

What would break, or what door would you accidentally leave open, if services passed user tokens between themselves?

> *Your answer:
You can’t reuse the user’s token because it represents the user’s identity and permissions, not the service’s identity. If services passed user tokens internally, every downstream service would inherit the user’s privileges, even when it’s not appropriate.
This could allow privilege escalation or unintended access (a service acting “as the user” without proper boundaries). M2M tokens ensure the service is explicitly trusted as itself, not impersonating the user.*

---

## 3. The tradeoff

The gateway and the auth-service share the same `SECRET_KEY` to verify tokens without making a network call on every request.

**What is the security risk of sharing this key?** What happens if it leaks?

And what would the alternative look like — verifying tokens by calling auth-service on every request instead? What does that cost you?

> *Your answer:
Sharing the SECRET_KEY reduces complexity and avoids a network call to auth-service on every request, but it is a sensitive shared secret. If it leaks, an attacker can forge valid JWTs for any user or role and fully bypass authentication.
The alternative—calling auth-service on every request—would be more secure in theory (central verification and easier revocation), but it adds latency, creates a single point of failure, and significantly increases load on auth-service.*

---

*Keep this file. You will refer back to it during the oral presentation.*
