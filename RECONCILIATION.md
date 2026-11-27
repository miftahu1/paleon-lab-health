# Site 2 Answer-Key Reconciliation

Baseline commit: 384c30e7f449c54e0ee0bda340b535cd1ace43e5
Review date: 2026-11-27
Live evidence date: 2026-11-27 UTC

Method: Independent review of actual AWS, DNS, HTTP, TLS,
installed software and effective Nginx configuration.
Paleon scanner results were not used to determine changes.

## SITE2-001
- Old: SPF neutral, Medium.
- New: Unchanged.
- Evidence: v=spf1 ?all.
- Reason: Neutral SPF provides no affirmative sender authorization.
  Domain impersonation remains a relevant risk.
- Reference: RFC 7208.

## SITE2-002
- Old: DMARC p=none, Medium.
- New: Exact record v=DMARC1; p=none; and rua absent.
- Severity: Medium, unchanged.
- Reason: Actual authoritative DNS configuration has no
  enforcement request or aggregate reporting destination.
- Reference: RFC 9989.

## SITE2-003
- Old: Common DKIM selectors absent, Low.
- New: Common selectors absent and authoritative zone records absent.
- Severity: Low, unchanged.
- Evidence: Nine selector queries returned NXDOMAIN.
  Complete Route 53 inventory contains no DKIM records or delegation.
- Reason: Limited selector discovery alone cannot prove universal
  absence; authoritative configuration provides additional evidence.
- Reference: RFC 6376.

## SITE2-004
- Old: CAA absent, Low.
- New: Unchanged.
- Evidence: Public DNS and authoritative zone contain no CAA.
- Reason: Missing optional certificate issuance restriction.

## SITE2-005
- Old: DNSSEC disabled, Low.
- New: Unchanged.
- Evidence: Route 53 NOT_SIGNING, no signing keys,
  no parent DS and no DNSKEY records.
- Reason: DNS authentication protection is absent.

## SITE2-006
- Old severity: High.
- New proposed severity: Medium.
- Evidence: Staging serves the same trusted-chain certificate
  as apex and www, but is excluded from its SAN entries.
  Default curl hostname validation rejects the connection.
- Reason: Service identity failure is established; actual
  interception or credential compromise is not.
- Parent HSTS includeSubDomains can affect staging access.
- References: RFC 9525 and RFC 6797.

## SITE2-007
- Old severity: High.
- New proposed severity: Low.
- Added synthetic_only: true.
- Evidence: Effective autoindex configuration, HTTP 200,
  rendered directory listing and three matching fixture hashes.
- Operator confirmed repository fixture content is synthetic.
- Reason: Directory listing is established, but exposure of
  actual patient records or other sensitive data is not.
- Reference: CWE-548.

## SITE2-008
- Old severity: Medium.
- New proposed severity: Low.
- Evidence: HSTS, CSP and X-Frame-Options absent on staging.
- Reason: Missing defensive controls are established, but no
  exploitable application-level attack has been demonstrated.
- Reference: OWASP Secure Headers Project.

## SITE2-009
- Old severity: Medium; claim: inferred.
- New proposed severity: Low; claim: observed.
- New classification: synthetic_version_indicator.
- Evidence: Nginx deliberately sets Apache/2.2.8 and PHP/5.6.40
  response headers. Installed Nginx package is 1.24.0-2ubuntu7.21.
- No installed Apache or PHP packages returned by package inspection.
- Reason: Header values are directly observed synthetic indicators,
  not confirmation of the advertised installed software.
- Existing confirmed-CVE guardrail clarified.

## Additional configuration evidence

- Ubuntu 24.04.4 LTS.
- Nginx configuration test passed; service active.
- Public ingress: TCP 80 and 443.
- SSH ingress restricted to individual administrator addresses.
- No public SMTP listener or MX record established.
- Main and www certificate verification successful.
- Certificate serial: 683b5f595c6d97a5a6c6f78154801ec7e14.
- Certificate expires 2027-02-04 14:40:35 UTC.
- Certbot renewal timer active; renewal not executed during review.
- Main site security headers present.
- Main site /uploads/ returns 404.
- Staging listing confirmed locally through HTTPS virtual host.
- All three deployed upload fixture hashes match repository files.

## Deployment drift

The EC2 repository remains on initial commit 85bca99,
with local infrastructure, Nginx and deployment script changes.

An untracked Terraform state file exists on EC2.
It was not opened, copied, staged or committed.

The deployed checkout was left untouched. The reconciliation
was performed in a separate CloudShell clone.

## Outstanding qualifications

- Severity ratings are independent contextual recommendations,
  not numerical severities mandated by the referenced standards.
- Apply consistent severity reasoning across all seven sites.
- External answer-key consumer compatibility remains unverified.
- Mail sending activity has not been independently established.
- Historical scanner scores remain unchanged.
- Supporting documentation requires consistency review.
- No new Paleon scans, deployment, DNS changes, service restarts,
  certificate renewal or Terraform apply performed.

## References

- https://www.rfc-editor.org/rfc/rfc7208.html
- https://www.rfc-editor.org/rfc/rfc9989.html
- https://www.rfc-editor.org/rfc/rfc6376.html
- https://www.rfc-editor.org/rfc/rfc9525.html
- https://www.rfc-editor.org/rfc/rfc6797.html
- https://cwe.mitre.org/data/definitions/548.html
- https://secure-headers-project.owasp.org/response-headers/


## Supporting documentation reconciliation

Review date: 2026-11-27
Evidence date: 2026-11-27 UTC

- README detection table aligned with all nine answer-key IDs,
  categories, claim strengths and revised severity values.
- SITE2-002: Removed nonexistent DMARC reporting address.
- SITE2-003: Corrected DKIM selector verification instructions.
- SITE2-006: Corrected SAN description and High-to-Medium severity.
- SITE2-007: Corrected README Medium rating to revised Low rating.
- SITE2-008: Corrected version-disclosure description to missing headers.
- SITE2-009: Corrected EOL software claim to synthetic version indicator.
- Architecture Nginx example aligned with the actual header override.
- Original documentation remains available in Git history and backups.

## Final administrative verification

- Temporary SSH ingress rule is absent.
- All three original SSH rules remain unchanged.
- Initial local validator completed with exit code 0.
- Terraform validation skipped because Terraform is unavailable.
- External answer-key consumer compatibility remains unverified.
- Historical validation scores remain unchanged.
- No deployment, Terraform apply or new Paleon scan performed.
