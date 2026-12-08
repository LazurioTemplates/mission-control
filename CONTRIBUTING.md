# Contributing to Mission Control

Mission Control is a template: Organizations adopt a release and take later
releases by merging their tags. A contribution keeps that path working.

1. Read [`AGENTS.md`](AGENTS.md) and [`docs/extending.md`](docs/extending.md).
2. Decide where the change belongs: reusable App code here, an
   Organization's records in its own data repository.
3. Work in a branch, run `bun run check` and `bun run build` in `app/v3`,
   and open a pull request with a `CHANGELOG.md` entry.
4. Keep data fictional and the license notices intact. Contributions are
   licensed under MIT, like the repository.

A change of a record schema is a change of the data contract: say in the pull
request how existing data repositories stay valid, or ship the migration.

## Publishing a release

A release is an annotated tag `v<version>` on the merged commit of `main` and
a GitHub Release on that tag; the Marketplace registry takes no other kind of
tag. Release tags are protected: once pushed, a tag cannot be changed or
deleted, so check it before you push it.

```sh
git fetch origin
git tag -a v<version> <merged commit> -m "mission-control <version>"
git cat-file -t v<version>        # must print "tag", not "commit"
git push origin v<version>
gh release create v<version> --verify-tag --title <version> --notes-file <notes>
```

Never let `gh release create` make the tag: without `--verify-tag` it creates
a lightweight one. The workflow `release-tag` fails on a pushed `v*` tag that
is not annotated, so such a mistake shows at once.
