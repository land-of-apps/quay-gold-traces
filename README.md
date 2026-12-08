# quay gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Quay: create and delete organization invalidate `['user']`, the list reads `['organization', 'superuser', ...]`](controls/quay-org-create-delete-invalidates-wrong-query-key/)

Quay is a container registry. In its new web interface, creating or deleting an organization refreshed the wrong cached data: the mutation hooks told the browser cache to refresh the 'user' data, while the organization list is cached under a different key. The success message shows, but the list does not change until the page is reloaded. PR 4325 consolidates the hooks so they refresh the list's own key. **Data correctness, caching, web UI.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/quay-org-create-delete-invalidates-wrong-query-key/diagrams/issue-flow.svg)](controls/quay-org-create-delete-invalidates-wrong-query-key/)

This case was captured from the upstream fix and has not been reproduced yet. The defect lives in the browser's query cache, which the server-side AppMap recorders do not see; the issue graph is drawn from the code at the commit before the fix.

Details: [controls/quay-org-create-delete-invalidates-wrong-query-key/](controls/quay-org-create-delete-invalidates-wrong-query-key/).
<!-- cover:end -->

AppMap gold trace review cases for quay: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/quay-org-create-delete-invalidates-wrong-query-key`](controls/quay-org-create-delete-invalidates-wrong-query-key) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
