# Adopting Mission Control into an Organization or a personal space

This is the procedure an agent follows when a person chooses "Přidat do
Organizace" or "Přidat do osobního prostoru" for Mission Control in the
Lazurio Marketplace, or asks for it in Chat. It follows LazurioPlatform
[`docs/marketplace.md`](https://github.com/Lazurio/LazurioPlatform/blob/main/docs/marketplace.md)
and the [Module Standard](https://github.com/Lazurio/LazurioPlatform/blob/main/docs/module-standard.md).

The brief names three things: the **release** (tag and full commit, as the
Marketplace registry records them), the **target** and the **start**: `empty`
(no plans) or `sample` (the fictional example plans of the release).

The target is an **Organization** or the **personal space** of the person
(their Personalspace, root decision
[0261](https://github.com/Lazurio/LazurioPlatform/blob/main/docs/decision-register.md)).
It is one procedure: the steps below hold for both, and a paragraph
**In the personal space** says where the personal space differs. It differs
only in who acts, who owns the repositories and what runs: the person founds
the module alone, both repositories are private repositories of their own
GitHub account, there are no Teams, and the App runs only in the person's
Environment, never in production.

**Nothing is merged, published, granted or started without the person's
explicit instruction.** The agent prepares pull requests and requests; every
merge, every publish of data and every access change is the person's
Publication. Where the person's rights do not reach, the agent prepares a
request for whoever may do it and goes on with the rest.

## 1. Check rights, name and compatibility

Do all of this live, before showing a plan.

1. **Who acts.** `gh api user --jq .login` is the person's login. Creating an
   Organization's Module needs an active Owner of the Organization:
   `gh api orgs/<Org>/memberships/<login> --jq .role` is `admin`. Otherwise
   prepare a request for an Owner
   (`gh api "orgs/<Org>/members?role=admin" --jq '.[].login'`): an issue in
   the Organization's root repository with the plan below, assigned to them.

   **In the personal space** the person founds it alone: `lazurio module list
   personalspace --json` lists the personal space without a reason only when
   this Environment's GitHub account holds it. Anything else (no personal
   space here, or another account's) stops the adoption; never adopt into
   someone else's personal space.
2. **The release.** Compare the released commit with the brief. A release
   tag is annotated, so the tag ref itself names the tag object; the commit
   is the peeled `^{}` line:

   ```bash
   git ls-remote https://github.com/LazurioTemplates/mission-control "refs/tags/<tag>^{}"
   ```

   Its first column must be the recorded commit. A mismatch, or no `^{}`
   line, stops the adoption.
3. **Name collision.** Mission Control's slug is `mission-control`. Look in
   the Organization's `modules.manifest.json` for a slot with that slug or
   path, and on GitHub for `<Org>/mission-control` and
   `<Org>/mission-control-data`.

   **In the personal space** the slug is `planning`: `lazurio module create`
   keeps `mission-control` for the root of an Organization and refuses it
   for a module (`reserved_slug`, Lazurio/LazurioPlatform#1436). The person
   still sees Mission Control: the App's title comes from the release. Look
   in the personal space's `lazurio module list personalspace --json` and on
   GitHub for `<login>/planning` and `<login>/planning-data`; the cases below
   hold the same, with `planning` for `mission-control`; where `planning` is
   taken by something else, the slug agreed with the person is used for
   `<slug>` below, everywhere the personal space names it.
   - Nothing there: go on with the slug `mission-control`.
   - The root's declared slots, not founded yet: the Organization root's
     `modules.manifest.json` declares `mission-control/` and
     `mission-control/db`, as the Organization template does, but there is
     no directory `mission-control/` in the root and no repository
     `<Org>/mission-control` or `<Org>/mission-control-data`. This is no
     collision: go on with the slug `mission-control`; step 3 founds those
     slots. A declared slot that names another repository, slug, branch or
     mount is refused by `lazurio module create` (`root-slot-mismatch`):
     treat it as an unrelated Module below.
   - The Organization already runs Mission Control (a fork of
     `LazurioTemplates/mission-control`, formerly `Lazurio/mission-control`,
     3.x or an earlier release of this template):
     this is not a new adoption. Take the release into the existing Module as
     an update ([`extending.md`](extending.md), "Taking a template release")
     and tell the person.
   - An unrelated Module or repository has the name: agree another slug with
     the person (for example `planning`) and use it below for the Module and
     its `<slug>-data` repository.
4. **Compatibility.** The Organization's Environments run a LazurioPlatform
   release that knows `start_script` and `build_output` (v0.1.11 or newer);
   Bun 1.5.0 is fetched by Lazurio when missing. **In the personal space**
   the Environment's LazurioPlatform must also provide a personal module's
   data at its start (Lazurio/LazurioPlatform#1442); `lazurio --version` and
   its release notes say whether it does. Without it the data repository is
   cloned only once, when the module is created, and not again after a
   restoration.

## 2. Show the plan and wait for confirmation

Show the person, in their language and in a few lines:

- the release (version, tag, commit) and that its code runs in the
  Organization's Environments (`bun install`, the tests, the App);
- the two private repositories that will be created: `<Org>/<slug>` and
  `<Org>/<slug>-data`;
- the Teams that get access, chosen from the Organization's real list
  (`gh api orgs/<Org>/teams --jq '.[].slug'`), never guessed; in the personal
  space none: the two repositories are `<login>/<slug>` and
  `<login>/<slug>-data`, private to the person (`<slug>` is `planning`
  unless step 3 agreed another);
- the plan prefix for the Organization's plan codes (2-6 capital letters,
  for example `ACME`);
- the start: empty, or the fictional example plans in the person's
  language (Czech or English);
- the pull requests that will wait for them.

Go on only after the person confirms this plan.

## 3. Create the Module

From a task worktree of the Organization's root repository:

```bash
lazurio module create <Org>/<slug> --stack vite-react --teams <team,team> --data --dry-run
lazurio module create <Org>/<slug> --stack vite-react --teams <team,team> --data --confirm <plan>
```

This creates the private Module repository with the scaffold, the private data
repository `<slug>-data` on branch `v3`, and declares both slots in the root
worktree. The root's pull request is the person's to merge.

With the slug `mission-control`, where the Organization root declares the
root-level slots `mission-control/` and `mission-control/db` (as the
Organization template does), the command founds them in place: the Module
goes to the root's `mission-control/`, not `workspace/`, its data to the
declared `mission-control/db`, and the root's pull request sets both slots
`active`. This needs a LazurioPlatform release with
Lazurio/LazurioPlatform#1473 (`lazurio --version` and its release notes say
whether it has it). An older release, or a root that does not declare the
slot, refuses the name (`reserved_slug`): wait for that release, or agree
another slug with the person as in step 1.

**In the personal space**, from a task worktree of the Personalspace
(`personalspace/<login>_GEN3/.worktrees/<task>`, on a branch other than
`main`):

```bash
lazurio module create personalspace/<slug> --stack vite-react --data --dry-run
lazurio module create personalspace/<slug> --stack vite-react --data --confirm <plan>
```

`<slug>` is `planning`, or the slug agreed in step 3. It creates
`<login>/<slug>` and `<login>/<slug>-data` (branch `v3`) as
private repositories of the person's account and declares both slots in the
task worktree's `modules.manifest.json`. Commit that file there, push the
branch and open the pull request into `<login>/<login>_GEN3`, as the
command's steps say; merging it is the person's. Lazurio provides the
module's data at its start only once the slot is in the Personalspace's
`main`.

## 4. Merge the release into the Module

In a worktree of the new Module, on a branch:

```bash
git fetch https://github.com/LazurioTemplates/mission-control.git "refs/tags/<tag>"
test "$(git rev-parse 'FETCH_HEAD^{commit}')" = "<commit>"
git merge --allow-unrelated-histories --no-ff --no-commit <commit>
```

Resolve so that the template's tree wins everywhere except the Organization's
identity, and remove the scaffold's App:

- remove every file only the scaffold had: `lazurio module create --data`
  writes its starter App into `app/v3` (not `app/v1`), so after the merge
  `app/v3` holds the scaffold's starter files beside the release's, and the
  App's check fails on them. List them and remove them:

  ```bash
  comm -23 <(git ls-tree -r --name-only HEAD | sort) \
           <(git ls-tree -r --name-only <commit> | sort) | xargs -r git rm -q --
  ```

  `apps[]` then lists only `app/v3`;
- `lazurio.module.json`: `id` and `company` of the Organization, the port lease
  the scaffold allocated, `apps` and `default_app` = `app/v3/package.json`;
- `app/v3/package.json` → `lazurio.runtime`: `id` `<org-lowercase>-<slug>-v3`,
  `company`, `module`; **in the personal space** keep exactly what the
  scaffold wrote (`company` is the person's login, the `id` is
  `personalspace-<slug>-v3`, the port lease is from the personal range),
  so that the Module never names its place anywhere else;
- `app/v3/config/data-repository.json`: the `remote` of `<Org>/<slug>-data`
  exactly as `db/repository-db.yaml` names it, `branch: v3`;
- `app/v3/src/instance/brand.ts`: the Organization's display name; in the
  personal space the name the person chooses (their own name, or the name
  of their business);
- `AGENTS.md`: keep it and add a section "This Organization's copy" (who
  reviews, where its data lives); in the personal space "This personal
  copy": whose it is, where its data lives, and that moving it into an
  Organization is planned but not built yet (root decision 0261), so nothing
  moves and no move is promised;
- keep `LICENSE` and `NOTICE.md`: MIT requires the notice.

Commit the merge, then check that the release stays an ancestor; this is what
lets later releases arrive as ordinary merges:

```bash
git merge-base --is-ancestor <commit> HEAD
cd app/v3 && bun install --frozen-lockfile && bun run check && bun run build
```

Push the branch and open a pull request in the Module. Do not merge it.

## 5. Prepare the data repository

In a worktree of `<Org>/<slug>-data`, on a branch from `v3`:

- copy `templates/data-repo/` of the release: `schemas/`, `scripts/`
  (the validator and its check bundle `mission-control-check.js`),
  `.github/`, `package.json` (the Bun its CI uses), `.gitattributes`,
  `.gitignore`, `README.md`, `AGENTS.md` and `data/mission-control/`;
- in `repository-db.yaml` keep `data_repo` as `lazurio module create` wrote
  it and take `schema`, `layout`, `generated_manifest` and `validate` from the
  template;
- set `plan_prefix` in `data/mission-control/mission-control.config.json` to
  the agreed prefix;
- for the `sample` start, also copy `templates/sample-data/<language>/data/`
  in the person's language (`cs` or `en`) and replace its prefix `EX` with
  the agreed one everywhere: plan codes and references, ids
  (`mcplan-ex-` → `mcplan-<prefix>-`), file names and evidence paths;
- run `bun scripts/validate.ts` in this worktree. It runs the App's own check
  (the Zod schemas with their refinements, the rules across records and the
  App's YAML parser), so a pass here is a pass in the App; there is no need
  to point the Module's `db/` at this branch. The App can check the same
  directory with its current code: `bun run validate -- --data <this
  worktree>` in `app/v3`;
- push and open a pull request into `v3`. Its CI job `validate` runs the same
  validator; once the data repository has it, an Owner makes `validate` a
  required check of `v3` (the Organization's ruleset), as for every Module's
  data. **In the personal space** the person may make it a required check
  of their own repository where their GitHub plan allows rules on a private
  repository; a free plan does not, and then the job still runs on every
  pull request.

## 6. After the person merges

- `lazurio module start <Org>/<slug>`, then open the App by its `runtime.url`
  and check the main path: the overview, a roadmap, a plan, an edit saved as a
  draft. Publishing that draft is a Publication into the Organization's data:
  only on the person's instruction, otherwise discard it.
- **Last step: access of Teams.** Set or confirm which Teams reach the Module
  and its data the same way as for every Module, in the Organization overview
  (Přehled Organizace) of Lazurio. The Marketplace has no access list of its
  own. Change access only on the person's instruction.

**In the personal space:** `lazurio module start personalspace/<slug>`,
and the same check of the main path; publishing the draft is a Publication
into the person's own data repository, again only on their instruction.
There is no access step: nobody but the person reaches the personal space,
and it has no production. Plans shared with other people belong in an
Organization. Moving a personal Module into an Organization is planned
(root decision 0261, target February 2027) but not built yet: until it is,
nothing moves from the personal space into an Organization, and the agent
promises no move. Today the person would adopt the template in the
Organization as well, beside their personal copy.

## Handoff

Tell the person, with links: the root pull request (slots), the Module pull
request, the data pull request, what each waits for and who decides it, and
any request prepared for someone with more rights. In the personal space the
first is the Personalspace's pull request, and all three are the person's.
