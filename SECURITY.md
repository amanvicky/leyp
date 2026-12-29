# Security Policy

leyp is a self-hosted job-hunt copilot: AI-tailored resumes and cover
letters, application tracking and a Gmail inbox view. It handles personal
data by design, so treat its data stores as sensitive.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's private vulnerability
reporting for this repository (Security tab). Do not open a public issue for a
security problem, and never attach real resumes, cover letters, inbox exports,
OAuth tokens, API keys or database dumps to a report. Redact personal data
from any example.

Especially in scope:

- Leaking stored resumes, applications, emails or profile data to another
  user, a third-party API, or a generated document meant for someone else
- OAuth/session token handling for Gmail or AI providers: storage, scope
  creep, or tokens reaching logs or the browser
- Prompt injection from job postings, emails or web pages that steers the AI
  into sending mail, changing applications, or revealing personal data
- SSRF or unsafe fetching of job-posting URLs
- Anything that sends email or submits an application without the user's
  explicit action

## Supported versions

The latest code on the main branch is supported. Fixes land there first.

## Self-hosting notes

Keep your instance private or behind authentication, use least-privilege
OAuth scopes, and rotate API keys if you suspect exposure. leyp is a personal
tool; it is not hardened as a multi-tenant public service.
