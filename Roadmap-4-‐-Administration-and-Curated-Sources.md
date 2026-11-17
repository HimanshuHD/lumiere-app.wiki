[All roadmaps](Product-Roadmaps) · [Release log](Release-Log)

Previous roadmap · [Roadmap 3 - Reader Workspace](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-3-%E2%80%90-Reader-Workspace
)

Next roadmap · [Roadmap 5 - Personal Workspace and Stable Release](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-5-%E2%80%90-Personal-Workspace-and-Stable-Release)

## Administration and Import Controls

Give the owner an admin workspace and establish safeguards for external imports.

### M4.1 - Admin Workspace

Land the admin workspace foundation from #40 before integrating #41. Coordinate queue acceptance across both issues in the same milestone.

[M4.1 - Admin Workspace](https://github.com/HimanshuHD/lumiere-app/milestones/M4.1%20-%20Admin%20Workspace) · v0.7.0

- [#40 · feat(admin): add dashboard and user access management alongside catalog administration](https://github.com/HimanshuHD/lumiere-app/issues/40)
- [#41 · feat(profile): add authenticated moderator requests and administrator approval workflow](https://github.com/HimanshuHD/lumiere-app/issues/41)

**Completion criteria**

Role management and moderator requests work for the owner, an ordinary user, and a moderator.

### M4.2 - Import Safeguards

The pilot gate stays active until both issues and OPDS acceptance pass. The import allowance applies to new canonical imports.

[M4.2 - Import Safeguards](https://github.com/HimanshuHD/lumiere-app/milestones/M4.2%20-%20Import%20Safeguards) · Internal checkpoint

- [#21 · fix(security): pin outbound DNS resolution to prevent rebinding](https://github.com/HimanshuHD/lumiere-app/issues/21)
- [#38 · feat(catalog): enforce import quotas, concurrency limits, and resource budgets](https://github.com/HimanshuHD/lumiere-app/issues/38)

**Completion criteria**

Controlled egress and import quotas pass hosted security, concurrency, and recovery checks.

## Curated OPDS and RSS

Publish and maintain external reading sources from the admin workspace.

### M4.3 - OPDS Directory

Depends on both milestones in the Admin Workspace and Import Safeguards milestones. Keep the initial verified Gutenberg eligibility rule. The source directory can include link-only listings.

[M4.3 - OPDS Directory](https://github.com/HimanshuHD/lumiere-app/milestones/M4.3%20-%20OPDS%20Directory) · v0.8.0

- [#62 · feat(admin): add curated source management](https://github.com/HimanshuHD/lumiere-app/issues/62)
- [#63 · feat(opds): add an OPDS directory and catalog browser](https://github.com/HimanshuHD/lumiere-app/issues/63)
- [#64 · test(catalog): verify OPDS compatibility and import eligibility](https://github.com/HimanshuHD/lumiere-app/issues/64)

**Completion criteria**

An admin publishes and pauses a catalog without redeploying. Eligible imports and link-only entries behave distinctly.

### M4.4 - RSS Previews

Reuse the source registry. Serve bounded cached previews and surface freshness. Keep article following and Read Later in the later backlog.

[M4.4 - RSS Previews](https://github.com/HimanshuHD/lumiere-app/milestones/M4.4%20-%20RSS%20Previews) · v0.9.0

- [#65 · feat(rss): add curated feed publishing and reading previews](https://github.com/HimanshuHD/lumiere-app/issues/65)
- [#66 · feat(sources): refresh RSS and Atom previews with last-good recovery](https://github.com/HimanshuHD/lumiere-app/issues/66)

**Completion criteria**

Published RSS/Atom feeds show cached entries, timestamps, and usable recovery during upstream failure.