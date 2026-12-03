---
exo__Asset_uid: 4eaceacd-c639-47d5-b11d-d90dfb5e43a7
exo__Asset_createdAt: 2026-12-03T22:44:54
exo__Asset_updatedAt: 2026-12-04T00:42:00
exo__Instance_class:
  - "[[8c5af681-3413-4219-8636-0ac229d1b253]]"
exo__Asset_createdBy: "[[b06d1ad4-6327-465d-9d6d-379d06f214d4]]"
exo__Asset_label: "req(exo): the published CLI declares no runtime dependencies, its bundle loads only Node built-ins and ships dist/bundled-packages.json, and a high advisory on a bundled package fails the npm-audit-exocortex job"
exo__Asset_isDefinedBy: "[[a64ca05b-ed45-4fbc-a8a9-54f9cfcf895c]]"
req__Requirement_status: "[[4bd932c2-2507-4a2d-b3f2-163e096bfa81]]"
req__Requirement_priority: "[[481c3be1-d05c-4b78-8a3c-c61308d40bf1]]"
req__Requirement_bindingClass: "[[f8841786-64c2-42a9-8b45-2d33fd6be87c]]"
req__Requirement_area: "[[bd76637d-5788-4c30-a3d8-c88dcdd9970f]]"
req__Requirement_author: "[[de20a3f1-7483-4714-ab28-b45f5cf02c76]]"
req__Requirement_section: "[[702bc34f-ebeb-4665-98c6-c673508afd99]]"
req__Requirement_shortName: Self-contained published CLI
req__Requirement_covers: "exo cli packaging — packages/cli declares no runtime dependencies (the bundle carries them); scripts/assert-cli-self-contained.mjs, run by the CLI build, fails on a non-built-in require/import in dist/index.js, on a bundle that cannot start from a directory without node_modules, and on a bundled package whose engines.node floor is above the CLI floor; the build writes dist/bundled-packages.json from the esbuild metafile; scripts/check-bundled-audit.mjs in the npm-audit-exocortex job fails on a high/critical advisory on a bundled lockfile node. Scope: packages/cli, scripts, .github/workflows/ci.yml."
req__Requirement_approvedAt: 2026-12-03T23:00:00
aliases:
  - "req(exo): the published CLI declares no runtime dependencies, its bundle loads only Node built-ins and ships dist/bundled-packages.json, and a high advisory on a bundled package fails the npm-audit-exocortex job"
---
# req(exo): the published CLI is self-contained and its bundled packages stay audited

## Job Story

When someone installs `@kitelev/exocortex-cli`, I want the install to fetch only the CLI
itself — because its build already bundles every third-party module it runs — and I want
the list of what is bundled to ship with the package, so that the versions that actually
run can be read from one file instead of from a `node_modules` tree that does not match the
bundle. And when a bundled package receives a high-severity advisory, I want the release
gate to go red even though, after this change, the package is declared as a development
dependency.

## Context

`packages/cli` is built by esbuild into one file, `dist/index.js` (`bundle: true`; only Node
built-ins are external). Its manifest still declared seven runtime dependencies (`commander`,
`fs-extra`, `glob`, `js-yaml`, `minimatch`, `nanotar`, `ora`), so every install fetched 34
packages that the CLI never loads, and readers of the installed `node_modules` saw versions
that differ from the bundled ones. Moving those declarations to `devDependencies` changes what
two CI gates see: `npm audit --omit=dev` stops judging the bundled code, and archgate CI-002
(`engines.node` of a published package versus its dependencies) stops reading the CLI. This
requirement adds the checks that take over both jobs, derived from the build itself (the esbuild
metafile), not from a hand-written list.

## Statement (Gherkin)

```gherkin
Feature: The published CLI is self-contained and its bundled packages stay audited

  Scenario: Installing the packed CLI fetches only the CLI
    Given the CLI package is packed with npm pack from packages/cli
    When the tarball is installed into an empty directory
    Then npm ls --all lists exactly one package, the CLI itself
    And the installed CLI prints its version and runs query, create --dry-run and set-property --help

  Scenario: The build fails when the CLI manifest declares a runtime dependency
    Given packages/cli/package.json
    When its dependencies, peerDependencies or optionalDependencies are not empty
    Then the self-containment check exits non-zero and names them

  Scenario: The build fails when the bundle loads a module that is not a Node built-in
    Given the CLI bundle dist/index.js has been built
    When a require, __require or import() call in it names a module that is not a Node built-in, or takes a non-literal argument
    Then scripts/assert-cli-self-contained.mjs exits non-zero and names that module
    And the CLI build script fails

  Scenario: The build fails when the bundle cannot start without node_modules
    Given the CLI bundle has been copied into a temporary directory with no node_modules above it
    When the copy is run with --version
    Then the self-containment check expects exit 0 and the version from packages/cli/package.json in the output
    And otherwise it exits non-zero

  Scenario: The build fails when a bundled package needs a newer Node than the CLI promises
    Given the esbuild metafile lists the packages bundled into dist/index.js
    When the engines.node floor of any bundled package is above the engines.node floor of the CLI
    Then the self-containment check exits non-zero and names that package

  Scenario: The bundle ships the list of what it bundles
    Given the CLI has been built
    Then dist/bundled-packages.json lists every package esbuild resolved as a module of the bundle, with its version and its lockfile path
    And a missing or empty esbuild metafile makes the build fail instead of writing an empty list

  Scenario: A high advisory on a bundled package fails the npm-audit-exocortex job
    Given dist/bundled-packages.json and an npm audit report of the root lockfile
    When the report carries a high or critical advisory on a lockfile node listed in dist/bundled-packages.json
    And the advisory's vulnerable range contains the version of that bundled node
    Then scripts/check-bundled-audit.mjs exits 1 and names the package
    And an advisory on a package that is not bundled, below high, or hitting only another copy of the name does not fail it
    And an inherited omit=dev does not remove the bundled nodes from the audit
    And a registry failure exits 2, retried by the CI step, and is never reported as clean
    And a missing or empty list, an entry that names no node of the root lock, or a missing lock exits 3
```

## Scope

- In: `packages/cli/package.json`, `package-lock.json`, `packages/cli/esbuild.config.mjs`, the
  two new scripts, the CI job `npm-audit-exocortex`, the header of archgate CI-002.
- Not in scope: the plugin bundle (it is not published to npm and has its own load check), the
  Dependabot grouping rules (groups are keyed by package name, not dependency type).

## Removing `minimatch` from the CLI manifest

The seventh declared dependency, `minimatch`, is removed rather than moved: no source file of the
CLI imports it (`git grep -c minimatch -- 'packages/*/src/**'` prints nothing). Three criteria, not one:

- the CLI's own declaration is gone (`packages/cli/package.json` has no `minimatch`);
- the copy its transitive requirer needs stays: `packages/cli/node_modules/glob` declares
  `minimatch`, so `packages/cli/node_modules/minimatch` remains in the lockfile (now `dev`);
- the behaviour that depends on it in the bundle is intact: the CLI's glob users
  (`NodeFsAdapter`, `wikilinkRewriter`) run through `query` and `create --dry-run` on a vault in
  the installed-tarball smoke of the PR. glob 14 resolves to `dist/esm/index.min.js`, which
  already inlines its own minimatch (and brace-expansion, path-scurry, minipass); the esbuild
  metafile therefore has glob as the only input of that chain, and no `minimatch` node of the
  lockfile is part of the published CLI.

## Limits stated rather than implied

- **The audit job turns red; it does not stop a release.** `npm-audit-exocortex` is not in
  branch protection's required set, and since #4488 Auto Release gates on the required set only —
  the same holds for the existing `npm audit --omit=dev` step in that job. This requirement keeps
  the audit's coverage of bundled code; making the audit a release blocker is a separate decision.

- **Code a package inlines into its own dist is listed and audited under that package only.**
  An advisory filed against `minimatch` does not reach the copy glob 14 inlined; it shows up only
  when glob itself is flagged or bumped.
- **The install scenario is a measurement, not an axis.** `npm pack` plus a clean install is
  measured in the PR (1 package against 34); the cause it depends on — an empty runtime
  dependency map — is guarded by an axis of the self-containment check.
- **The load scan reads the text of the bundle.** It checks every `require`, `__require` and
  `import()` call written in `dist/index.js`; aliased or computed loaders that are not written as
  such a call are outside it (the current bundle has none: `module.require`, `createRequire`,
  `require.resolve`, `eval(` and `new Function(` occur 0 times).

## Approval

Approved 2026-12-03 by the orchestrator of the night watch under the founder's mandate (RFC
f4218cfc, the founder's decision of 2026-12-03 15:02: both stages in one PR, released in the
daytime). `approvedBy` is left empty on purpose: it names the person who approved, and the founder
did not review this text.
