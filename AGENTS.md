# Source maintenance

Keep the original v3 API, source notices and explicit backport provenance.
`upstream` is read-only; publish focused changes only to the owned `origin` main
branch. Never rewrite published history or retag upstream releases.

Build, test and scan jobs use compatible GitHub-hosted runners with minimal
read permissions (owner directive, 2026-11-13). Preserve native platform
requirements; use private JIT only for needs hosted runners cannot meet.
CodeQL is allowed.

Qualify changes with the original tests and upstream security regressions, then
validate the new workflow revision on its hosted runner before releasing it. Keep
credentials, private machine identities and local paths out of commits,
public documentation and release text.
