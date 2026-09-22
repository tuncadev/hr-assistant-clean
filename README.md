# HR Assistant

Historical application source retained after a security cleanup.

Committed credentials, applicant databases, CV documents, extracted CV pages,
and generated reports have been removed from reachable Git history. The deployment
webhook has been disabled. Runtime functionality is not maintained as part of
this cleanup; an existing hosted copy may still contain old data or secrets.

Do not restore old databases, credentials, or report archives into Git. Any
future reuse requires new credentials and private runtime storage. Revoke the
previously exposed Google service-account key through the owning cloud account.

Use a fresh clone after the history rewrite. Merging old branches can restore
the removed history.
