# AICrea Data Retention and Security Policy

**WORKING DRAFT — ENGINEERING VALIDATION REQUIRED**
Effective date: [EFFECTIVE DATE]

AICrea applies data minimisation and access controls to information handled by the service. This policy must be completed against production configuration before publication.

## Data categories and retention schedule
The operator must insert verified retention periods for:
- original uploaded source videos and temporary processing copies: [VERIFY ACTUAL LIFECYCLE];
- generated MP4 outputs stored for users: [RETENTION WHILE ACCOUNT ACTIVE / USER DELETION RULE];
- account and authentication records: [PERIOD];
- operational and security logs: [PERIOD];
- copyright notices, counter-notices and enforcement evidence: [PERIOD / LEGAL HOLD RULE];
- backups and disaster-recovery copies: [ROTATION AND DELETION WINDOW];
- billing and tax records: [STATUTORY PERIOD].

Do not publish a deletion promise until the application, database, object storage, queues, caches, logs and backups have been tested.

## Security controls
Controls should include least-privilege access, private object storage, short-lived signed URLs, per-user authorisation checks, secrets management, encryption in transit and at rest where supported, administrative audit logs, rate limiting, incident response, vendor review and periodic access review.

## Legal holds and complaints
Where necessary to comply with law, investigate abuse, respond to a valid complaint or establish/defend legal claims, AICrea may preserve a limited copy or record for a documented period. Access should be restricted and the hold removed when no longer necessary.

## Incident response
The operator will assess suspected personal-data breaches and make notifications to authorities and affected individuals within the time limits required by applicable law.

## Contact
Security/privacy reports: [SECURITY / PRIVACY EMAIL].
