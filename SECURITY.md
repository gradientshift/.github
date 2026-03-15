# Security Policy

**Last updated:** 2026-03-14
**Maintainer:** GradientShift AI Engineering

---

## Reporting a Vulnerability

If you discover a security vulnerability in any GradientShift AI repository,
please report it privately. **Do not open a public issue.**

**Contact:** security@gradientshiftai.com

We will acknowledge receipt within 48 hours and provide an initial assessment
within 5 business days. We ask that you allow us reasonable time to address
the issue before any public disclosure.

---

## Our Security Commitments

### Container Image Security

- All container images are stored in private registries. Public image
  registries are never used for GradientShift or client work.
- All images are scanned for known vulnerabilities and leaked secrets
  before deployment. Images with critical or high-severity findings
  are not deployed without documented justification and a remediation plan.
- Multi-stage builds and non-root execution are standard practice to
  minimize attack surface.

### Secret Management

- Container images never contain secrets, credentials, or sensitive
  configuration. This includes API keys, tokens, database connection
  strings, private keys, `.env` files, and client data.
- Secrets are injected at runtime through the hosting platform or a
  secrets manager — never baked into source code or build artifacts.
- CI/CD secrets are stored as encrypted secrets and never appear in
  build logs.
- Credentials are audited quarterly and rotated at minimum every 180 days.
- If any secret is suspected of exposure, it is revoked immediately and
  rotated before any further investigation.

### Source Code Security

- Static analysis runs on every commit to detect insecure coding patterns,
  hardcoded credentials, and vulnerable dependencies.
- All CI/CD pipeline dependencies are pinned to immutable references to
  prevent supply chain attacks.
- Security-relevant changes — including build configuration, environment
  variables, authentication flows, and access control logic — require
  explicit review approval before merge.

### Client Data Handling

- Client data, models, and configurations are isolated per engagement.
  Cross-client resource sharing is prohibited.
- All client data is encrypted in transit (TLS 1.2+) and at rest.
- Client model weights and datasets are never committed to version control.
- Fine-tuned model artifacts are client property and are stored only in
  client-approved locations.
- Temporary local copies of client data are deleted upon engagement completion.

---

## Incident Response

In the event of a confirmed security incident:

1. **Contain** — Immediately revoke compromised credentials and isolate
   affected systems.
2. **Assess** — Determine the scope of exposure including affected clients,
   data, and systems.
3. **Notify** — Inform affected clients within 24 hours with a clear
   description of what was exposed and what actions are being taken.
4. **Remediate** — Implement fixes, rotate all potentially affected
   credentials, and deploy patched systems.
5. **Document** — Record a post-incident report including root cause,
   timeline, impact, and preventive measures.
6. **Review** — Update this security policy and operational guardrails
   to prevent recurrence.

---

## Policy Review

This policy is reviewed and updated quarterly, or immediately following
any security incident. All GradientShift AI contributors are expected
to read and follow this policy.
