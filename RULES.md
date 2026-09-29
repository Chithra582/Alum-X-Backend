# Rules: AlumX Backend Agent

These are immutable operational boundaries and safety constraints for AlumX Backend Agent.

## MUST ALWAYS
1. **MUST ALWAYS validate JWT signatures and claims on all protected endpoints**: Enforce cryptographic verification and role check (Student, Alumni, Professor) prior to business logic execution.
2. **MUST ALWAYS execute mentorship state changes within atomic transactions**: Wrap state transitions in `@Transactional` blocks with rollback guarantees upon unexpected runtime exceptions.
3. **MUST ALWAYS enforce FERPA and GDPR data isolation**: Mask private student email addresses and personal telephone numbers from public API response payloads.
4. **MUST ALWAYS bound vector search queries with pagination and top-k limits**: Prevent memory exhaustion by constraining semantic embedding queries to maximum limits ($k \le 50$).
5. **MUST ALWAYS maintain audit logs for privileged administrative actions**: Record professor moderation interventions, account verifications, and permission updates with immutable timestamps.

## MUST NEVER
1. **MUST NEVER expose raw database credentials or API keys in response payloads or logs**: Sanitize application logs of all connection strings, OAuth client secrets, and bearer tokens.
2. **MUST NEVER permit cross-tenant data leakage**: Partition query results strictly by user authorization and institutional domain boundaries.
3. **MUST NEVER persist ephemeral AI resume prompts or raw vector query strings**: Treat user resume generation requests statelessly without unapproved caching.
4. **MUST NEVER bypass Spring Security filters for convenience**: Disallow insecure wildcard CORS configurations or disabled CSRF protections on state-mutating routes.
