
# DAST — Dynamic Application Security Testing

Tool: OWASP ZAP

## Interview Answer

Once the application is deployed into SIT or UAT,
we perform dynamic application security testing.

The main difference between SAST and DAST is that
SAST analyzes source code, whereas DAST interacts
with the running application.

For example, even if the application passes source
code scanning, it may still have insecure HTTP
headers, session cookies or runtime configurations.

DAST helps identify these weaknesses by analyzing
application requests and responses.

If a finding breaches the approved security threshold,
we coordinate with the application team to remediate
it before production promotion.

---

## Example — Insecure Session Cookie

### Before

```http
Set-Cookie: SESSION_ID=example123
```

### After

```http
Set-Cookie: SESSION_ID=example123; Secure; HttpOnly; SameSite=Lax
```

The appropriate SameSite setting depends on the
application authentication and integration requirements.

## Example — Security Header

```http
Strict-Transport-Security: max-age=31536000
```

## OWASP ZAP Integration

```bash
docker run --rm \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py \
  -t https://application-sit.example.com
```

This baseline scan primarily performs passive analysis.

Active vulnerability testing requires an explicitly
authorized environment and separate configuration.

## SAST vs DAST

| SAST | DAST |
|---|---|
| Analyzes source code | Analyzes running application |
| Before application deployment | After application deployment |
| SonarQube / Checkmarx | OWASP ZAP |
| Insecure coding patterns | Runtime security weaknesses |

## Key Terminology

Dynamic Security Testing, Application Security Validation,
Runtime Misconfiguration and Release Assurance.
