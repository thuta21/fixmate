---
name: security-and-hardening
description: Hardens code against vulnerabilities. Use when handling user input, authentication, data storage, or external integrations. Use when building any feature that accepts untrusted data, manages user sessions, or interacts with third-party services.
---

# Security and Hardening

Adapted from Addy Osmani's agent skills (MIT, see `LICENSE`).

Treat every external input as hostile, every secret as sacred, and every
authorization check as mandatory.

**Use when** the change touches user input, auth, sensitive data, external
APIs, uploads, webhooks, payments, PII, or LLM features.

## 1. Threat Model First (5 minutes)

1. **Trust boundaries** — where untrusted data enters: requests, forms,
   uploads, webhooks, third-party API responses, queues, server-fetched URLs,
   LLM output.
2. **Assets** — credentials, PII, payment data, admin actions, money movement,
   internal network access.
3. **Quick STRIDE pass** per boundary:

| Threat | Ask | Mitigation |
| --- | --- | --- |
| Spoofing | Can someone impersonate a user/service? | Authentication, signature checks |
| Tampering | Can data be altered? | Integrity checks, parameterized queries, HTTPS |
| Repudiation | Can an action be denied later? | Audit logs for security events |
| Information disclosure | Can data leak? | Field allowlists, generic errors |
| Denial of service | Can it be overwhelmed? | Rate limits, size caps, timeouts |
| Elevation of privilege | Can a user gain extra rights? | Authorization checks, least privilege |

4. **Write one abuse case** for the change and make it a test.

## 2. Rules

**Always**

- Validate input at the boundary with a schema (e.g. zod, pydantic).
- Parameterize queries; never concatenate input into SQL, shell, or paths.
- Keep framework output escaping on; no `innerHTML`/`eval` with user data
  (sanitize with DOMPurify if HTML is unavoidable).
- Check **authorization**, not just authentication: can *this* user act on
  *this* resource?
- Hash passwords with bcrypt/scrypt/argon2.
- Session cookies: `httpOnly`, `secure`, `sameSite`.
- Set security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options).
- Restrict CORS to known origins.

**Ask the user first**

- New or changed auth flows, roles, or permissions
- Storing a new category of sensitive data
- New external integrations, CORS changes, file upload handlers
- Changes to rate limiting

**Never**

- Commit secrets. If one reaches Git, it's compromised: tell the user to
  rotate it, then clean history.
- Log passwords, tokens, or full card numbers.
- Trust client-side validation as a security boundary.
- Store auth tokens in `localStorage`.
- Expose stack traces or internals in user-facing errors.

## 3. Specific Risks

- **SSRF** — for any user-influenced server fetch (webhooks, import-from-URL,
  previews): https only, allowlist hosts, reject private/loopback/link-local
  IPs (incl. `169.254.169.254`) for every resolved address, and disable
  redirects. DNS can rebind between check and fetch; for high-risk paths pin
  the resolved IP or use a filtering agent.
- **Uploads** — allowlist MIME types, cap size, check magic bytes when it
  matters; never trust the extension.
- **Sensitive fields** — strip `passwordHash`, tokens, etc. from responses.
- **Rate limiting** — stricter on login, reset, and other expensive or
  sensitive endpoints.
- **LLM features** — model output is untrusted input (no SQL, shell, `eval`,
  `innerHTML`); the system prompt is not a security boundary, enforce
  permissions in code; keep secrets and other tenants' data out of prompts;
  scope tool permissions and confirm destructive actions; cap tokens, rate,
  and loop depth; partition RAG data per tenant.

## 4. Dependencies

- Find the real install root and package manager (lockfile + CI agree). Stop
  if there are competing lockfiles.
- Run the manager's native audit. Triage by severity **and reachability**:
  reachable critical/high → fix now; dev-only or unreachable → fix soon or
  record why with a review date.
- Never run forced remediation (`npm audit fix --force`). Never
  blanket-approve install scripts.
- Review new dependencies for maintenance, provenance, release age, and
  typosquats (`crossenv` vs `cross-env`). Audits don't catch newly malicious
  packages.

## 5. Secrets

`.env`, `.env.local`, `*.pem`, `*.key` stay ignored; commit only
`.env.example` with placeholders. Before committing:

```bash
git diff --cached | grep -iE "password|secret|api_key|token"
```

## Red Flags

- User input reaching queries, shell, HTML, or `eval`
- Endpoints without authorization checks
- Wildcard CORS, no rate limit on auth
- Server fetching user URLs without an allowlist
- Secrets in code, logs, or LLM prompts

## Done When

- [ ] Trust boundaries named; one abuse case tested
- [ ] Input validated at the boundary; queries parameterized; output encoded
- [ ] Authorization checked on every protected action
- [ ] No secrets in code, logs, or history
- [ ] Errors reveal no internals
- [ ] No reachable critical/high audit findings left unaddressed
- [ ] SSRF and LLM-output checks applied where relevant
