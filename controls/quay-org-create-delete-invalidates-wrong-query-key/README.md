# Quay: create and delete organization invalidate `['user']`, the list reads `['organization', 'superuser', ...]`

<!-- cover:start -->
## At a glance

Quay is a container registry. In its new web interface, creating or deleting an organization refreshed the wrong cached data: the mutation hooks told the browser cache to refresh the 'user' data, while the organization list is cached under a different key. The success message shows, but the list does not change until the page is reloaded. PR 4325 consolidates the hooks so they refresh the list's own key. **Data correctness, caching, web UI.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced yet. The defect lives in the browser's query cache, which the server-side AppMap recorders do not see; the issue graph is drawn from the code at the commit before the fix.

How it could be recorded: [Recording](#recording).

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       quay/quay
    what it is     Container registry. The new web UI is a React application that reads
                   from the Quay API through TanStack Query (React Query), a client-side
                   cache keyed by arrays
    stack          TypeScript, React, @tanstack/react-query. The server (Python, Peewee)
                   is not involved in this defect
    BASE           2bcc11c5aa95a50e4ead48b6ee505fd6f6cc28de   parent of the fix
    HEAD           dff9fa8af8d92c81fe30c4c76d641105618b4510   "web: consolidate organization hooks
                                                              and fix cache invalidation
                                                              (PROJQUAY-6522) (#4325)"
    pull request   https://github.com/quay/quay/pull/4325
    taxonomy       AI-04  reimplemented helper: a new copy of an existing function, paths diverge
                   AI-08  cache with no invalidation path
    crawl record   files/crawl-record.json (both records, agent: Claude_Code, kind: fixes)
    status         captured, not reproduced
    recordable     not with the server-side AppMap workflow. The defect is in the browser
                   cache. See "Recording" below

HEAD is the fix. The defect is on BASE. Two taxonomy records point at this one PR and are
kept together here.

## The defect, read from the code at BASE

`web/src/hooks/UseOrganizations.ts` reads the organization list under two keys:

```ts
useQuery(['organization', 'superuser', 'organizations'], ...)   // line 31
useQuery(['organization', 'superuser', 'users'], ...)           // line 40
```

Two separate hooks perform the mutations. `web/src/hooks/UseCreateOrganization.ts`:

```ts
onSuccess: () => {
  onSuccess();
  queryClient.invalidateQueries(['user']);
},
```

and `web/src/hooks/UseDeleteOrganizations.ts` has the same `invalidateQueries(['user'])`.
React Query invalidation matches keys by prefix. `['user']` is not a prefix of
`['organization', 'superuser', 'organizations']`, so the list queries are not marked stale.
The create request succeeds, the success toast shows, and the table keeps serving the
cached list until its own stale time passes or the page reloads. AI-04 is the cause (the
mutation hooks were written separately from the hook that owns the keys) and AI-08 is the
effect (a cache with a write path that does not reach it).

## The fix

Both mutation hooks are deleted and their mutations moved into `UseOrganizations.ts`
next to the queries they must invalidate. Each `onSuccess` invalidates `['user']`,
`['organization', 'superuser', 'organizations']` and `['organization', 'superuser', 'users']`.
Full diff in `files/fix.diff` (3 files).

## Why nothing names it

CWE has no entry for a client cache whose write path misses its read key. Lint rules for
React Query check hook usage, not key agreement between files. In a trace it is the
checklist item "a cache written by one path and never invalidated by the path that
changes the data", visible only if the cache client is recorded.

## Recording

AppMap records server processes. This defect never reaches the server in a distinguishable
way: the POST to create an organization and the following GET of the list are both correct.
The missing event is a client-side `invalidateQueries` call with the right key. Options for
a later phase, in order of fidelity:

1. Record the React hooks in a jsdom test (Vitest or Jest, whichever the `web/` package
   uses at BASE) with `appmap-node`. `appmap-node` instruments Node code, so a test that
   renders `useCreateOrganization` inside a `QueryClientProvider`, fires the mutation with
   `createOrg` mocked, and then checks `queryClient.getQueryState([...organizations]).isInvalidated`
   would give a trace with the `invalidateQueries` call and its argument. BASE: one call,
   key `['user']`. HEAD: three calls.
2. A Playwright test against a running Quay with a network log. The shape is one
   `POST /api/v1/organization/` followed by no `GET /api/v1/superuser/organizations/`
   until reload. This shows the effect, not the cause.

Either is a client-side trace and is outside the six-stage protocol as written.

## Reproduction plan (not run)

Option 1 above, as a unit test in `web/src/hooks/__tests__/` in the project's runner.
Expected: the `isInvalidated` assertion on the organizations key fails on BASE and passes
on HEAD. The `['user']` assertion passes on both, as the control.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-04 and AI-08 crawl records, verbatim
    files/fix.diff            the fix, web/src/hooks/ only
