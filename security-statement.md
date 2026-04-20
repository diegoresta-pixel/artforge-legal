# Security Statement — ArtForge

**Developer:** Diego Resta  
**Contact:** diego.resta@mmstech.com.br  
**Last updated:** April 2026

---

## Overview

ArtForge is an Atlassian Forge app built on the Atlassian Forge platform. This document describes the security practices and measures applied to the development, deployment, and operation of the app.

---

## Platform Security

ArtForge is built exclusively on the **Atlassian Forge platform**, which provides:

- **Sandboxed execution** — app functions run in isolated environments managed by Atlassian
- **No external servers** — the app does not run on developer-owned infrastructure
- **Tenant isolation** — all data stored by the app is isolated per Atlassian site (tenant)
- **HTTPS enforcement** — all communication between the app and Atlassian APIs is encrypted via HTTPS

For detailed information about Forge platform security, refer to the [Atlassian Forge Security documentation](https://developer.atlassian.com/platform/forge/security/).

---

## Authentication and Authorization

- The app uses **Atlassian's built-in authentication** — no custom authentication mechanisms are implemented
- API calls to Jira and Confluence are made using Atlassian Forge's `.asUser()` context, ensuring user-level permission enforcement
- The app only accesses resources the authenticated user has permission to access
- No passwords or Atlassian credentials are stored by the app

---

## Data Storage

ArtForge stores the following data in **Atlassian Forge KV Storage**:

| Data | Purpose |
|---|---|
| Admin configuration (field IDs, Confluence URL, repo workspace/user/branch) | Required for the app to function |
| Repository access token (API token) | Used to authenticate read-only requests to the configured repository |
| Agent roles (prompts and templates) | Used by the CrisAI orchestrator to generate artifacts |

**Key security properties of stored data:**

- All data is stored in Atlassian-managed infrastructure, isolated per tenant
- The repository access token is stored in KV Storage and transmitted directly to the configured repository API — it is never sent to developer-owned servers
- Agent roles (prompts/templates) do not contain personal data
- No issue content, code, or user data is persisted by the app — data flows through function execution only

---

## External API Access

ArtForge makes read-only calls to the following external services, based on administrator configuration:

| Service | Endpoint | Data Sent | Purpose |
|---|---|---|---|
| Bitbucket Cloud | api.bitbucket.org | Repository path, access token | Read source code files |
| GitHub | api.github.com | Repository path, access token | Read source code files |
| GitLab | gitlab.com | Repository path, access token | Read source code files |

**Only the provider configured by the administrator is accessed.** No data is sent to any other external service or developer-owned server.

All external requests use HTTPS. The app only reads file contents — it does not write to, modify, or delete any repository data.

---

## Principle of Least Privilege

ArtForge requests only the minimum permissions required to operate:

| Scope | Reason |
|---|---|
| `read:jira-work` | Read issue fields to generate artifacts |
| `write:jira-work` | Save generated artifacts to issue custom fields |
| `read:cmdb-object:jira` | Read Assets objects (Product and Module names) |
| `read:page:confluence` | Read Confluence pages for documentation context |
| `read:confluence-content.all` | Read Confluence page content |
| `search:confluence` | Search for relevant documentation pages |
| `storage:app` | Store configuration and agent roles in Forge KV Storage |

The app does not request admin-level permissions, user management permissions, or any write access to Confluence.

---

## Vulnerability Management

- The app is built using Atlassian Forge's managed runtime (Node.js), which receives security patches from Atlassian
- Dependencies are reviewed periodically and updated to address known vulnerabilities
- The app does not execute user-supplied code

---

## Incident Response

In the event of a security incident related to ArtForge, the developer will:

1. Investigate and assess the scope of the incident
2. Notify affected customers via the Atlassian Marketplace listing and/or direct contact
3. Release a fix or mitigation as quickly as possible
4. Provide a post-incident summary if required

To report a security vulnerability or concern, contact: **diego.resta@mmstech.com.br**

---

## Compliance

- The app is built and operated in compliance with the [Atlassian Marketplace Partner Agreement](https://www.atlassian.com/legal/marketplace/atlassian-marketplace-vendor-agreement)
- Data handling complies with the **Brazilian General Data Protection Law (LGPD — Lei nº 13.709/2018)**
- For EU customers, data processing follows GDPR principles where applicable

---

## Contact

For security questions, vulnerability reports, or data-related requests:

**Diego Resta**  
Email: diego.resta@mmstech.com.br
