# Apache Causeway SimpleApp agent guidance

Work from the application repository root.
Write Markdown prose with one sentence per source line.
Follow the [branch and commit conventions](.agents/standards/commit-messages.md).

## Verification

Run applicable checks and report failures, skips and anything left unverified.
Check `git diff --check` and `git diff --cached --check`.
For documentation and agent instructions alone, check links, examples, formatting and skill references without a Java build.

For application changes check `mvn --version` against Java 21 in [pom.xml](pom.xml).
For domain changes run `mvn -pl module-simple-tests -am verify` and inspect the test reports.
Include [webapp-tests](webapp-tests/pom.xml) for application changes and run `mvn clean install` from the root as in [build.sh](build.sh) for the full reactor.
For UI changes launch with `mvn -pl webapp spring-boot:run` after installation and follow the [README](README.adoc).
Record the database profile and browser used.

## OpenSpec

OpenSpec is optional.
Use the OpenSpec CLI and [local workflow](.agents/standards/openspec-workflow.md).
Start with `$openspec` for routing or `$openspec-oneshot` to run through archive.
Keep one active change per worktree.
By default have a second agent run `openspec-review` after implementation and before archive.
Commit the report separately and only push on request.
Run `openspec validate "<name>" --type change --strict` before archive and validate affected main specs after sync.
Keep synced specs and archived changes together in version control.

## Shared skills

The [lock](.agents/upstream.lock) records the reviewed [source revision](https://github.com/apache/causeway-agent-skills).
Propose shared fixes upstream and keep project guidance here.
To update, set `tool` to the absolute path of the reviewed source checkout's `scripts/sync.sh` and `revision` to its full commit ID.
From the application root preview with `"$tool" --revision "$revision"`, review the plan and run `"$tool" --revision "$revision" --apply`.
Repeat the preview and commit the managed files and lock together.
Use the default layout without `--harness`.
