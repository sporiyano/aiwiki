# Duplicate topics reconciled into existing AIWiki articles — 2026-12-20

The following Wiki of Ohara source articles were reviewed against already published AIWiki articles. Their principal business-relevant guidance overlaps existing reader-focused content; re-publishing them as separate short articles would duplicate topics. The imported files remain in the migration source archive. This records a content disposition, **not a new article publication**.

| Imported source | Existing AIWiki article | Reason to merge |
|---|---|---|
| `articles/least-privilege.md` | [Limiting AI access to business systems](../wiki/Limiting-AI-access-to-business-systems.md) | The AIWiki guide already maps tasks to narrow grants, reviews actual permissions, tests permitted and denied actions, and tracks permission growth. |
| `articles/secrets-management.md` | [Protecting API keys in AI powered business apps](../wiki/Protecting-API-keys-in-AI-powered-business-apps.md) | For AI business deployments, the existing guide addresses secret inventory, protected server storage, restricted scope, rotation, revocation and vendor acceptance tests. |
| `articles/prompt-template-versioning.md` | [Testing prompt changes before release](../wiki/Testing-prompt-changes-before-release.md) | Existing guide covers versioned prompts, test baselines, release approval, rollback and regression review. |
| `articles/retrieval-access-control.md` | [Checking document permissions in AI search](../wiki/Checking-document-permissions-in-AI-search.md) | Existing guide covers ingestion-time permissions, query-time enforcement, cache and permission-change tests. |
| `articles/prompt-injection.md` | [Protecting AI customer service from hidden instructions](../wiki/Protecting-AI-customer-service-from-hidden-instructions.md) | Existing AIWiki guide explains trust boundaries, untrusted messages, tested defenses, bounded tools and human authorization for a small-business case. |

The destination pages were read on 2026-12-20. No claim is made that a source file was imported verbatim or that a separate article was created. Future revisions may recover specific omitted details where useful to nontechnical business readers.
