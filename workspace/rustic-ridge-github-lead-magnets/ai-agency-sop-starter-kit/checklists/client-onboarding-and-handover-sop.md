# Client Onboarding and Handover SOP

> Goal: run AI automation projects consistently from kickoff to handover, with clear access, security, testing, documentation, training and maintenance steps.

**Client:** [Company] · **Project:** [Name] · **Project lead:** [Name] · **Client owner:** [Name] · **Kickoff date:** [YYYY-MM-DD] · **Target launch:** [YYYY-MM-DD]

---

## 1. Kickoff and scope

- [ ] Signed agreement / statement of work in place, including scope, deliverables, timeline and payment terms.
- [ ] Kickoff meeting held with client owner and key users.
- [ ] Goals, success metrics and baseline measurements confirmed (see the [audit questionnaire](../templates/ai-workflow-audit-questionnaire.md)).
- [ ] In-scope and out-of-scope items written down and agreed.
- [ ] Communication channel, meeting cadence and escalation contacts agreed.
- [ ] Change-request process explained (how new requests are scoped, priced and approved).

## 2. Access and security

- [ ] List every system, account and integration the project needs.
- [ ] Request **least-privilege** access (only what is needed, for as long as needed).
- [ ] Use the client's preferred secure method for sharing credentials. **Never** ask for passwords in email, chat or shared documents.
- [ ] Prefer dedicated service accounts or API keys owned by the client, so access can be revoked without disrupting staff accounts.
- [ ] Store secrets only in approved secret managers or platform credential stores, never in plain files, prompts or logs.
- [ ] Enable multi-factor authentication where available.
- [ ] Record who has access to what, and review it at handover.
- [ ] Confirm data protection requirements: what personal or confidential data is processed, where it is stored, retention, and any restrictions on third-party AI providers.
- [ ] Agree whether test environments and anonymised or sample data will be used during build.

## 3. Build

- [ ] Solution design / workflow diagram reviewed with the client.
- [ ] Naming conventions for workflows, fields and variables agreed.
- [ ] Error handling defined: retries, alerts, fallback to manual process.
- [ ] Human review steps included where mistakes are costly.
- [ ] Logging enabled so issues can be diagnosed.
- [ ] Prompts and AI outputs evaluated and recorded in the [prompt evaluation log](../templates/prompt-evaluation-log.csv).

## 4. QA and testing

- [ ] Test plan written with realistic test cases, including edge cases and bad inputs.
- [ ] End-to-end tests run in a test environment or with test data.
- [ ] Integrations checked: correct data mapping, permissions and rate limits.
- [ ] Failure scenarios tested (missing data, API errors, timeouts, duplicate triggers).
- [ ] Output quality reviewed against agreed criteria; pass rate recorded.
- [ ] Client user acceptance testing (UAT) completed and sign-off recorded.
- [ ] Rollback plan documented.

## 5. Launch

- [ ] Launch date and time agreed with the client.
- [ ] Production credentials and configuration verified.
- [ ] Monitoring and alerting confirmed (who gets notified, and how).
- [ ] Hypercare period agreed (e.g. close monitoring for the first 1–2 weeks).
- [ ] Baseline vs. post-launch metrics plan agreed.

## 6. Documentation

- [ ] Workflow overview: purpose, trigger, steps, systems involved
- [ ] Architecture / data-flow diagram
- [ ] Configuration details and where credentials are stored (not the secrets themselves)
- [ ] Prompt versions and evaluation results
- [ ] Known limitations and manual fallback procedure
- [ ] Troubleshooting guide for common errors
- [ ] Change log

## 7. Training

- [ ] Training session(s) delivered to users and administrators
- [ ] Recording and written guide shared
- [ ] Users shown how to handle exceptions and escalate issues
- [ ] Client administrators shown how to manage access and credentials
- [ ] Questions and feedback collected

## 8. Handover and maintenance

- [ ] Ownership of accounts, workflows and credentials transferred to the client where agreed
- [ ] Access no longer needed by the agency removed or downgraded
- [ ] Maintenance responsibilities agreed: monitoring, updates, model or API changes, costs of third-party tools
- [ ] Support terms, response times and contact channels confirmed
- [ ] Review meeting scheduled (e.g. 30 days after launch) to compare results against baseline
- [ ] Final handover sign-off recorded

## Handover sign-off

| Item | Client owner | Agency lead | Date |
|---|---|---|---|
| Documentation received | ☐ | ☐ | |
| Training completed | ☐ | ☐ | |
| Access transferred / reviewed | ☐ | ☐ | |
| Maintenance agreement confirmed | ☐ | ☐ | |
