# Public profile and skill text privacy

For public field lists, ownership boundaries, dated test evidence and outstanding database checks, see [Profile and skill privacy: controls and evidence](profile-skill-security.md).

The local app rejects recognizable email addresses, phone numbers (7 or more digits with common separators), numbered street addresses, and PO boxes in saved public profile and skill fields. The checks run in form validation and again in save services. Normalization also handles full-width characters, invisible separators, hashtags, and common [at]/[dot] disguises.

`supabase/public_text_privacy.sql` is part of the 11-file fresh database setup order in [README](../README.md#step-3--configure-the-database) and enforces the same policy on PostgreSQL inserts and updates. Its triggers are verified by `npm run test:database` (PGlite), `tests/profile-and-skills.live.mjs` (`LIVE-PRF-07`, `LIVE-SKL-07`), and the `local-supabase-security` CI job. It does not alter ownership policies or inspect private authentication email fields. Existing records in an upgraded database are not automatically cleaned; an existing record containing blocked text must be cleaned before it can be updated.

This is best-effort pattern detection. Spelled-out numbers, unusual/international address formats, and deliberate disguises can evade it. Long numeric identifiers and address-like harmless text can produce false positives. Do not describe it as a guarantee that personal information cannot be shared. User-entered text across multiple fields can also disguise contact information.

Verification: `node tests/profile-and-skills.mjs` includes blocked and allowed examples, and verifies rejected service calls never reach the database client. Tests use a mock client and do not establish live trigger enforcement.
