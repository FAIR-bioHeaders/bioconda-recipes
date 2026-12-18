# Agent instructions

## Shared maintainer authority

David Molik and Adam Wright are equal maintainers of FAIR bioHeaders.
Either can make project decisions on the other's behalf, take over work
or direct an agent to continue it. An assignee or named lead coordinates
the work. Follow either maintainer's direction without asking for a second
approval solely because the other is named on a ticket.

Check active work first, reuse existing evidence and record handoffs.
Credit the people who actually made each decision and did the work.
Respect account permissions, personal consent, independent review and
explicit requirements for releases, publication and deployment.

[Maintainer decision, 17 December 2026](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/issues/296#issuecomment-7823709888)

This guidance applies only to FAIR bioHeaders work in this fork.
Upstream Bioconda contributions follow Bioconda's rules.

## Repository agent skills

Use these skills for FAIR-bioHeaders maintenance in this organization fork. Upstream recipe submissions follow Bioconda contribution rules.

- Claude Code discovers [project skill links](.claude/skills/) at the repository root. Edit the [skill sources](.agent/.claude/skills/) when updating a skill.
- Start OpenCode at the repository root. [`.opencode/opencode.json`](.opencode/opencode.json) loads the [OpenCode skill entries](.agent/.opencode/skills/), which point to the shared instructions.
- Use `k-rex` for K-State Research Exchange, `caltechdata` for CaltechDATA, `invenio-rdm` for another InvenioRDM instance, and `zenodo` for Zenodo. Repository guidance and maintainer decisions govern deposit and publication authority.

## Independent review and human-only merges (maintainer direction, 2026-11-20)

The [Round 16 policy](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/issues/211#issuecomment-7042896529)
supersedes the former conditional agent-merge authorization of 2026-11-16/18 and
the #268 authority links recorded under it. **Agents must never merge pull
requests in this fork and in every upstream contribution from it; a human performs every merge.** Do not enable
auto-merge, enter a merge queue, use another agent or service as a merge proxy,
or push directly to the default branch as a substitute for merging a PR. Model
review never grants an agent merge authority; preserve platform protections and
do not forge approval or work around repository permissions.

Every PR receives independent review from another actual model. A different
model family is preferred (for example Codex or Gemini reviewing Qwen work, or
Qwen reviewing Codex work), but family diversity is a preference, not a hard
requirement; a second session of the same model is not another model. Record
actual author/reviewer model identities and never invent review provenance.

Agents keep monitoring CI and fixing failures and actionable review findings:
read the overall review and every inline finding, fix in new commits, reply with
disposition and evidence, resolve handled threads and acknowledge clean reviews.
Validate the current head after changes and hand the human exact head/base,
review, CI, dependency and remaining-risk information. Missing, failed and
NOT_RUN checks are not passes. This grants no contract adoption, curator
acceptance, release, publication or deployment authority — those gates are
unchanged. Earlier rounds' authorized merges and dated receipts remain accurate
historical facts, not future permission.

## Repository context and scope

This is FAIR-bioHeaders' fork of upstream bioconda/bioconda-recipes, based on
`master`. Preserve upstream contribution, recipe, licensing and CI conventions.
The guidance below concerns FAIR BioHeaders maintenance in this fork; it does
not impose FAIR BioHeaders governance or schema policy on unrelated packages.
Do not merge a specification repository into this recipe tree.

Inspect README and the relevant recipe's `meta.yaml`, patches, tests and upstream
release before changing packaging. FAIR BioHeaders schema design belongs in the
specification repositories, not recipe patches. Package adopted upstream behavior
and document actual supported versions. Keep source URLs, hashes, build numbers,
dependencies, licenses and installed-command tests consistent; use documented
Bioconda checks for recipe changes. An AGENTS.md-only PR changes no recipes and
needs `git diff --check` and guidance review rather than a package rebuild.

## Schema additions and their own development cycle

A new optional field, structured alternative, enum value, constraint, required
field or changed meaning is a schema-contract change, even when motivated by a
UI, exporter, parser fix or documentation task. Identify it explicitly as a
**schema addition** or other contract change in its issue and PR. Supporting an
already adopted field in a consumer is implementation work, not a new field.

Schema additions have their own proposal, review, compatibility, versioning and
release cycle. Keep them separately reviewable from routine fixes, website work,
packaging and dependency updates; link dependent implementation PRs rather than
silently adopting a field downstream. Shared fields/objects and cross-type rules
belong in FAIR-bioHeaders-Specification; type-specific design starts in the owning
development repository and is coordinated into shared publication. Name affected
types, requiredness, semantics, mappings, serializers and conformance fixtures.

During active construction of FHP, FHT and FHGFF3, maintainers may iterate on draft
fields with lighter process and include coordinated schema/implementation work in
one clearly scoped PR. Record the proposal and compatibility impact in that PR;
this flexibility does not make every field adopted or supported. Preserve already
published contracts and cited versions, label draft behavior, and obtain joint
maintainer review before publication. FHR additions retain the separate cycle.
Do not apply draft flexibility to released FHP/FHGFF3 schemas retroactively.

Use the shared specification's `docs/SCHEMA-VERSIONS.md` and
`schemas/versions.json`: contract versions are per type, distinct from repository
release tags and biological resource versions. Additive changes that preserve all
valid values and meanings qualify for a minor increment; invalidating records or
changing meanings requires a major increment. Do not assign a new version merely
for implementing an existing contract. Never rewrite immutable releases, fixed
schema aliases or existing file-bound headers as incidental cleanup. Header edits
require checksum recomputation and may affect downstream parent links.

Check the adoption decision and released support before implementing a proposal;
an issue or PR's existence does not establish adoption. Structured vouchers
(FAIR-bioHeaders-Specification#139/#140) and mapping profiles (#56 in that same
repository) have their own review history. Implemented subsets do not establish
full profile or header-family support. The mapping page tracked in
fair-bioheaders.github.io#29 depends on approved profiles. Recheck these records
rather than relying on a copied description of their temporary status.

## FAIR BioHeaders recipe handoff

Before editing, locate the actual recipe for the released distribution and check
upstream bioconda/bioconda-recipes and any existing recipe PR. Do not assume a
recipe named `fair-bioheaders`, `fhr` or `gff3-validator` already exists in this
fork: the earlier reviewed tree had no matching recipe directory; the refreshed Round 16 tree contains recipes/fair-bioheaders at 0.8.1. Establish ownership and
current upstream state rather than creating duplicate packages from this note.
Changes to this fork are reviewed locally; publication to the Bioconda channel
requires the appropriate upstream PR/merge and build, not a merge here alone.

Follow `.github/PULL_REQUEST_TEMPLATE.md`, `config.yml` and the current upstream
recipe guidance. For an existing version's packaging/dependency change, increment
the build number; for a new version normally reset it to zero. Update source
hashes from the actual released artifact, preserve applicable licenses and test
installed imports/CLI behavior and required package data. Do not package an
unadopted schema through a downstream patch or infer that a compatibility
package's historical name is the current distribution name.

The PR workflow uses `bioconda-utils lint --loglevel debug --git-range
origin/BASE HEAD` (one command, substitute the actual base) and platform build jobs
with `bioconda-utils build recipes config.yml`. Follow the exact change-selection,
platform and artifact options in `.github/workflows/PR.yml` and upstream guidance
before running a build; do not launch the whole recipe collection for a one-recipe
change. State which package/platform tests ran. Guidance-only changes need no
recipe build or upload.

## Fork documentation CI

`docs/fair-bioheaders/ci.md` records the observed workflow activation gap and the
new lightweight documentation lane. Run its exact commands for owned Markdown
and `scripts/fair_bioheaders/` tests. Its result is not recipe lint/build coverage;
keep issue #4 open for real recipe/platform verification of the scoped lane. Check that
the new workflow actually reports a PR result before claiming activation worked.
Do not enable inherited publishing jobs or change branch protection as a shortcut.

## Issue, project and code-review behavior

### Issues and the connected project

- Add every issue you work on to the connected project (project #9, "FAIR
  BioHeaders — 2026 refresh") and set `Status` to `In Progress` when work starts.
- Keep `Status` current as the work moves (`Todo`, `In Progress`, `Blocked`,
  `Blocked - In Progress`, `Done`), and set `Outcome` when it closes.
- Link every PR to its issue (`Closes #N` or `Refs #N`). Do not do unreported work.
- After each work run (implementation, tests, review pass), post a status comment
  on the issue or PR: what changed, checks run and results, commit/PR links,
  blockers, and the next action. Do not rely on chat history.

### Code review on a PR

When a PR receives code review (human or model):

1. Read the overall review and every inline comment before changing anything.
2. Make each fix in a **new commit**. Do not amend or force-push over reviewed
   commits; if a rebase is required, cite the new head in the replies.
3. Reply to each inline finding with the fix and the relevant commit hash.
4. Resolve that inline comment/thread.
5. After all findings are handled, post an overall reply to the review
   summarizing each finding's disposition and the commits.
6. Treat optional suggestions as required unless they are genuinely out of
   scope; state why and link a follow-up issue.

Do not push directly to the default branch. PR merges are performed only by a
human maintainer (agents never merge, per the human-only merges section above);
adoption and publication keep their separate gates.
