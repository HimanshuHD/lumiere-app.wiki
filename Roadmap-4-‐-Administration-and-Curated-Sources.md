[All roadmaps](Product-Roadmaps) · [Release log](Release-Log)

Previous roadmap · [Roadmap 3 - Reader Workspace](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-3-%E2%80%90-Reader-Workspace
)

Next roadmap · [Roadmap 5 - Personal Workspace and Stable Release](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-5-%E2%80%90-Personal-Workspace-and-Stable-Release)

## Administration and Import Controls

Give the owner an admin workspace and establish safeguards for external imports.

### M4.1 - Admin Workspace

[M4.1 - Admin Workspace](https://github.com/HimanshuHD/lumiere-app/milestone/10) · **Complete** · [Published in v0.7.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.7.0)

- [#40 · feat(admin): add dashboard and user access management alongside catalog administration](https://github.com/HimanshuHD/lumiere-app/issues/40) · [PR #199](https://github.com/HimanshuHD/lumiere-app/pull/199)
- [#41 · feat(profile): add authenticated moderator requests and administrator approval workflow](https://github.com/HimanshuHD/lumiere-app/issues/41) · [PR #200](https://github.com/HimanshuHD/lumiere-app/pull/200)
- [#171 · feat(admin): add a dedicated Featured Picks workspace](https://github.com/HimanshuHD/lumiere-app/issues/171) · [PR #202](https://github.com/HimanshuHD/lumiere-app/pull/202)
- [#173 · feat(admin): add a dedicated Book Categories workspace](https://github.com/HimanshuHD/lumiere-app/issues/173) · [PR #203](https://github.com/HimanshuHD/lumiere-app/pull/203)

**Completion criteria**

Administrators can manage access, review moderator and category requests, and curate Featured Picks. Readers see their request outcomes in Profile, and administrator-only routes enforce role restrictions.

**Completion evidence**

- [x] All four delivery issues and [#201 admin UI polish](https://github.com/HimanshuHD/lumiere-app/issues/201) were accepted on staging. [PR #204](https://github.com/HimanshuHD/lumiere-app/pull/204) · [Staging promotion 48926343681](https://github.com/HimanshuHD/lumiere-app/actions/runs/48926343681) at `d8bcce5f01e9749b70da62413c3cb21a4fa95bf1`.
- [x] [Release validation 48926898781](https://github.com/HimanshuHD/lumiere-app/actions/runs/48926898781), [Production sign-off](https://github.com/HimanshuHD/lumiere-app/actions/runs/48926898781/job/150479526101), and [Pages validation 48926898745](https://github.com/HimanshuHD/lumiere-app/actions/runs/48926898745) passed.
- [x] [Release PR #205](https://github.com/HimanshuHD/lumiere-app/pull/205) shipped `195ba62402d2bb9759faad208edf659cf76cf112` in [production promotion 48927858682](https://github.com/HimanshuHD/lumiere-app/actions/runs/48927858682). [v0.7.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.7.0) was published at that commit.

### M4.2 - Import Safeguards

[M4.2 - Import Safeguards](https://github.com/HimanshuHD/lumiere-app/milestone/11) · **Complete** · [Published in v0.7.1](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.7.1)

- [#21 · fix(security): pin outbound DNS resolution to prevent rebinding](https://github.com/HimanshuHD/lumiere-app/issues/21) · [PR #212](https://github.com/HimanshuHD/lumiere-app/pull/212), [PR #213](https://github.com/HimanshuHD/lumiere-app/pull/213)
- [#38 · feat(catalog): enforce import quotas, concurrency limits, and resource budgets](https://github.com/HimanshuHD/lumiere-app/issues/38) · [PR #206](https://github.com/HimanshuHD/lumiere-app/pull/206), [PR #208](https://github.com/HimanshuHD/lumiere-app/pull/208)
- [#177 · fix(ci): restore staging sign-off and PR retargeting after startup failures](https://github.com/HimanshuHD/lumiere-app/issues/177) · [PR #209](https://github.com/HimanshuHD/lumiere-app/pull/209), [PR #210](https://github.com/HimanshuHD/lumiere-app/pull/210)
- [#207 · feat(admin): manage catalog import limits and pause from the Admin workspace](https://github.com/HimanshuHD/lumiere-app/issues/207) · [PR #211](https://github.com/HimanshuHD/lumiere-app/pull/211)

**Completion criteria**

Controlled egress and import quotas pass hosted security, concurrency, and recovery checks.

**Completion evidence**

- [x] All four issues were accepted on staging. Catalog browsing and book import exercised the Supabase fallback with Render suspended. [Staging promotion](https://github.com/HimanshuHD/lumiere-app/actions/runs/49286377812).
- [x] [Release PR #214](https://github.com/HimanshuHD/lumiere-app/pull/214) shipped `0c12c3b0dbfdc1c26ec7e137694951e658ce2571` in [production promotion 49300962900](https://github.com/HimanshuHD/lumiere-app/actions/runs/49300962900).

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