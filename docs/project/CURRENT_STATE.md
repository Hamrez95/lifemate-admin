# Command Center: source status and verification

This is a guide to evidence, not a release ledger or a report on a live installation. See the [README](../../README.md) for a current source map and local setup.

## Where to look

- [Open Admin issues](https://github.com/Hamrez95/lifemate-admin/issues?q=is%3Aissue+is%3Aopen): current public work and unresolved gates. The [master roadmap issue](https://github.com/Hamrez95/lifemate-admin/issues/49) provides product context; dated milestones are historical, not assignments.
- [Admin workflow runs](https://github.com/Hamrez95/lifemate-admin/actions): check the exact revision and workflow outcome. The [CI definition](../../.github/workflows/ci.yml) and [QA definition](../../.github/workflows/qa.yml) specify what they exercise.
- [Data-source parity map](../architecture/ADMIN_DATA_SOURCE_PARITY.md): route and adapter ownership, contracts and intentional unavailable states. Verify the current route/parser before quoting a dated note.
- [Core source](https://github.com/Hamrez95/LifeMate): the Admin API, workforce auth Edge function and canonical database migrations. Changes in this repository do not deploy those services.
- [Delivery runbooks](../operations/README.md): deployment and recovery safeguards, not proof a production step occurred.

## Report verification precisely

| Evidence | What it establishes | What it does not establish |
| --- | --- | --- |
| Type checks, unit tests and loopback build | The tested revision builds and passes the checked contracts. | That users can sign in or a provider is configured. |
| Synthetic browser QA | The fixture-backed interaction, permission-denial, visual/accessibility or auth path works as tested. | That actual staff roles, real MFA/SMS or production data behave the same way. |
| An isolated integration test | The tested behavior works against the contributor's compatible Core/Supabase setup. | That a shared or production deployment matches it. |
| A separately verified deployment | The exact deployed revision and observed behavior, where authorized. | Readiness of untested environments, providers, workflows or clinical use. |

The historical [roadmap](ROADMAP.md) and [backlog](COMMAND_CENTER_BACKLOG.md) help explain older design decisions. Use issue state and verified source as planning inputs; do not treat archived action items or old live-environment snapshots as current instructions.
