# Archived — this page moved

**Commit convention now lives at [https://fredericrous.github.io/githooks/commit-convention.html](https://fredericrous.github.io/githooks/commit-convention.html).**

This wiki is no longer maintained. Its pages were migrated into the
repository's `docs/` directory, which is versioned with the code, reviewed in
pull requests, and published as a site.

That mattered more than the move: several pages here had drifted into being
actively wrong. Opt-Out described `hook.skip` as matching by glob — the exact
coupling the project removed — and recommended `rm $(git rev-parse
--git-dir)/hooks/*`, which deletes hooks other tools installed.
Hooks-implemented listed nine checks where there are twenty. A wiki cannot be
reviewed alongside the change that invalidates it, which is how it got there.

The original text remains in this wiki's git history.
