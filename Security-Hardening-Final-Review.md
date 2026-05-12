# Security Hardening Final Review

This page is the wiki orientation for the final human security review. The
versioned checklist lives in the repository as
[docs/SECURITY_HARDENING_FINAL_REVIEW.md](https://github.com/marcofortina/custodia/blob/master/docs/SECURITY_HARDENING_FINAL_REVIEW.md).

Run this review after the release-candidate matrix has passed and before making
a production-ready claim.

## What it covers

- Web Console admin mTLS, Web MFA, session cookies and same-origin mutation
  guards, including the explicit pre-session login handoff exception.
- Metadata-only Web pages for secret versions, access grants, audit exports,
  revocation and enrollment workflows.
- API mTLS, admin identity, CRL freshness and revoked-serial drills.
- Audit coverage for admin mutations and export integrity evidence.
- Bare-metal package payload, systemd hardening, runtime permissions, manpages
  and operator docs.
- Kubernetes Helm fail-closed profile checks, Lite PVC persistence, server/signer
  separation, NetworkPolicy/ingress boundaries and container scanning.
- External production evidence for HSM/PKCS#11, WORM/SIEM/Object Lock, database
  HA, Valkey HA, backup/restore, disaster recovery and penetration testing.

## Stop conditions

Stop promotion when the review finds open critical issues, especially:

- Web/API paths exposing plaintext, DEKs, application private keys, ciphertext
  bodies or recipient envelopes.
- Browser mutations accepted cross-origin.
- Revoked clients still accepted after CRL publication.
- Admin mutations without audit evidence.
- Kubernetes Lite without durable PVC-backed SQLite storage.
- Full deployments using SQLite or memory-only shared-state substitutes.
- Production claims backed only by SoftHSM, MinIO or other lab substitutes
  without independent governance evidence.

## Relationship with the release matrix

[[Release Readiness Matrix|Release-Readiness-Matrix]] proves that checks and
smokes were executed. This review proves that a human has inspected the security
boundary, deployment assumptions and external evidence before promotion.

Do not use the review as a waiver mechanism. Critical findings block promotion
unless the affected deployment target, package format or feature is removed from
the release scope.
