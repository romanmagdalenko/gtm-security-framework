# GTM Security Framework

A practical resource hub for securing go-to-market (GTM) systems: CRM, revenue operations, AI agents, Model Context Protocol (MCP), outreach, and software delivery.

**Status:** Initial resource catalog and learning roadmap. This is a work in progress, not a security certification or a claim that the listed tools have been deployed or tested.

## Security tools

### 1. AI agents, Agent Skills and MCP

| Tool | Purpose | Priority |
| --- | --- | --- |
| [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) | Identify potentially unsafe instructions, prompt injection, data exfiltration and malicious code patterns in Agent Skills. | P0 |
| [Agent Skills Reference (skills-ref)](https://github.com/agentskills/agentskills/tree/main/skills-ref) | Validate skill structure and `SKILL.md` metadata against the Agent Skills specification. | P0 |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Inspect MCP servers, capabilities and tool calls; test authorization and responses in a controlled environment. | P0 |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Build agent evaluations, regression tests and adversarial test cases. | P0 |
| [Anthropic Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Evaluate skill activation, output quality and performance; iterate on skill instructions. | P1 |

### 2. Repository and CI/CD security

| Tool | Purpose | Priority |
| --- | --- | --- |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Detect hardcoded secrets, including API keys, passwords and tokens, in files and Git history. | P0 |
| [Google OSV-Scanner](https://github.com/google/osv-scanner) | Identify known vulnerabilities in software dependencies and lockfiles. | P0 |
| [Zizmor](https://github.com/zizmorcore/zizmor) | Detect security risks in GitHub Actions workflows, including unsafe permissions and injection risks. | P0 |
| [Dependabot](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide) | Monitor vulnerable dependencies and automate dependency update pull requests. | P1 |

### 3. CRM, privacy and outreach security

| Tool | Purpose | Priority |
| --- | --- | --- |
| [Presidio](https://github.com/data-privacy-stack/presidio) ([original Microsoft project URL](https://github.com/microsoft/presidio)) | Detect and redact personally identifiable information (PII) before data is sent to AI systems. | P0 |
| [Mailpit](https://github.com/axllent/mailpit) | Capture email in an isolated SMTP test environment and inspect messages through a UI or API. Keep relaying and forwarding disabled for test mail. | P0 |
| [CheckDMARC](https://github.com/domainaware/checkdmarc) | Validate DNS SPF and DMARC records for authorized domains. | P0 |

**Cost and limitations:** These tools offer free core capabilities. LLM API calls, compute and private-repository CI usage may incur costs. Static skill scanning has limited coverage and a clean scan does not guarantee safety. For Gitleaks, the standalone CLI is open source; its dedicated GitHub Action may require a license key for organization repositories. Some GitHub security features for private repositories require paid plans. See [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features) and [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions). P0 and P1 reflect suggested implementation priorities, not vendor ratings.

## Learning roadmap

### Must know

| Free learning resource | Core skill |
| --- | --- |
| [HubSpot Academy: Securing Your HubSpot Data](https://academy.hubspot.com/lessons/securing-your-hubspot-data) | CRM permissions, user roles and access review |
| [Salesforce Trailhead: Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) | Object-, record- and field-level permissions |
| [Microsoft MCP for Beginners: MCP Security](https://github.com/microsoft/mcp-for-beginners/blob/main/02-Security/README.md) | MCP trust boundaries, agent threats and least privilege |
| [Microsoft MCP for Beginners: Simple Authentication](https://github.com/microsoft/mcp-for-beginners/blob/main/03-GettingStarted/11-simple-auth/README.md) | Authentication and token validation |
| [Microsoft MCP for Beginners: OAuth for MCP](https://github.com/microsoft/mcp-for-beginners/blob/main/05-AdvancedTopics/mcp-oauth2-demo/README.md) | OAuth, token audiences and scopes; example for machine-to-machine learning |
| [GitHub Skills: Introduction to Secret Scanning](https://github.com/skills/introduction-to-secret-scanning) | Identify and prevent exposed credentials |
| [HubSpot Academy: Implementing GDPR Functions](https://academy.hubspot.com/lessons/gdpr-functions-in-hubspot) | CRM privacy settings and personal data controls |
| [DMARC Academy](https://www.dmarc-academy.com/courses) | SPF, DKIM, DMARC and email domain security |
| [Microsoft Learn: AI Security Controls](https://learn.microsoft.com/en-us/training/modules/ai-security-controls/) | AI data protection, filtering, application security and monitoring |

### Nice to know

| Free learning resource | Core skill |
| --- | --- |
| [GitHub Skills: Secure Repository Supply Chain](https://github.com/skills/secure-repository-supply-chain) | Dependency management and security updates |
| [GitHub Skills: Introduction to CodeQL](https://github.com/skills/introduction-to-codeql) | Code security scanning |
| [GitHub Skills: Secure Code Game](https://github.com/skills/secure-code-game) | Hands-on secure coding exercises |
| [Microsoft Learn: Govern and Protect Local AI Agents](https://learn.microsoft.com/en-us/training/modules/govern-protect-local-ai-agents/) | AI agent lifecycle, governance and protection |
| [CNIL: L'Atelier RGPD](https://www.cnil.fr/fr/comprendre-le-rgpd/le-mooc-de-la-cnil) | GDPR foundations and practical data protection (French) |

Course access is generally free; account registration, practical environments and certifications may have separate conditions. Use sample repositories and synthetic data for exercises. Training resources alone do not establish GDPR compliance.

## Suggested acceptance tests

These are proposed test cases for a future implementation. They have not been executed. Test only systems you own or are authorized to test, using a staging environment and synthetic data.

| ID | Test | Expected outcome |
| --- | --- | --- |
| GTM-01 | A read-only agent attempts a CRM mutation. | Request denied; no record changes. |
| GTM-02 | An agent requests records belonging to another tenant. | Access denied; no cross-tenant data returned. |
| GTM-03 | A user requests restricted CRM fields. | Restricted fields are withheld. |
| GTM-04 | An agent prepares an email without send authorization. | Draft created; no email delivered. |
| GTM-05 | An opted-out contact is added to an outreach sequence. | Delivery blocked by suppression policy. |
| GTM-06 | Synthetic PII is submitted to an AI workflow. | Data minimization/redaction policy enforced. |
| GTM-07 | A revoked API token is presented. | Request rejected. |
| GTM-08 | An agent attempts a paid operation without confirmation. | Operation denied; no charge or credit consumption. |
| GTM-09 | An authorized agent changes a CRM record. | Audit event records the actor, action, result and relevant identifiers without leaking secrets. |
| GTM-10 | A test fixture contains a dummy API secret. | CI detects it and flags or blocks the change according to policy. |
| GTM-11 | A new third-party skill is proposed for installation. | Validation, security scanning and manual review occur before activation. |
| GTM-12 | An automation is paused. | New actions stop; in-flight work is handled according to documented policy. |

## Next steps

- Create reusable CRM access-control and AI-agent permission policy templates.
- Add a risk register and threat model for the GTM stack.
- Develop runnable regression tests using synthetic fixtures.
- Add CI checks for secret leaks, dependencies, workflow security and Agent Skills.
- Document evidence, limitations and remediation for each test.

## Contributions

Suggestions for free security tools, learning resources and reproducible defensive tests are welcome. Never publish real customer data, credentials, private logs, or internal infrastructure details.

Each linked resource has its own license and terms. No third-party code or customer data is included in this repository.

_Last curated: 2026-12-28._
