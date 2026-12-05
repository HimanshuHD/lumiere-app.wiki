[All roadmaps](Product-Roadmaps) · [Release log](Release-Log)

Previous roadmap · [Roadmap 1 - Hosted Pilot](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-1-%E2%80%90-Hosted-Pilot)

Next roadmap · [Roadmap 3 - Reader Workspace](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-3-%E2%80%90-Reader-Workspace)

## Startup and Catalog Access

Make the hosted baseline reliable and establish the catalog permissions required by Discover.

### M2.1 - Hosted Startup

Hosted Startup is complete and published as [v0.2.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.2.0). It uses the accepted [v0.2.0-rc.1](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.2.0-rc.1) revision, `3d01109`, which [deployed to production](https://github.com/HimanshuHD/lumiere-app/actions/runs/46353017915). This release covers the startup screen, transitions, and loading improvements. Catalog Authority remains a separate milestone.

See [#26](https://github.com/HimanshuHD/lumiere-app/issues/26) for startup measurements and [#51](https://github.com/HimanshuHD/lumiere-app/issues/51) for hosted acceptance.

[M2.1 - Hosted Startup](https://github.com/HimanshuHD/lumiere-app/milestones/M2.1%20-%20Hosted%20Startup) · v0.2.0

- [#26 · perf(startup): investigate slow initial loading and add a lightweight static loading screen](https://github.com/HimanshuHD/lumiere-app/issues/26)
- [#51 · test(deploy): validate startup and transitions on the hosted Pages build](https://github.com/HimanshuHD/lumiere-app/issues/26)

**Completion criteria**

Accepted PR head has green CI and hosted navigation, startup failure, and reduced-motion evidence.

### M2.2 - Catalog Authority

[M2.2 - Catalog Authority](https://github.com/HimanshuHD/lumiere-app/milestone/5) · Internal checkpoint complete

The completed Catalog Authority checkpoint is included in the regular [v0.3.0 release](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.3.0) alongside Shared Discovery.

Catalog roles, edition moderation, and the catalog admin follow-up are complete. [PR #160](https://github.com/HimanshuHD/lumiere-app/pull/160) deployed revision `6c2c824b` to [production](https://github.com/HimanshuHD/lumiere-app/actions/runs/46887398645), and the owner confirmed the production smoke test passed.

- [#39 · feat(auth): introduce administrator and catalog moderator permissions](https://github.com/HimanshuHD/lumiere-app/issues/39)
- [#37 · feat(catalog): add admin moderation and prevent blocked editions from being re-imported](https://github.com/HimanshuHD/lumiere-app/issues/37)
- [#158 · fix(catalog): address preview issues in dialogs, admin rows, and Standard Ebooks browsing](https://github.com/HimanshuHD/lumiere-app/issues/158)

**Completion criteria**

Admin, moderator, and ordinary-user tests prove catalog visibility and access rules.

## Discover and My Library

Give readers one path from finding a shared book to saving and resuming it.

### M2.3 - Shared Discovery

[M2.3 - Shared Discovery](https://github.com/HimanshuHD/lumiere-app/milestone/6) · **Complete** · [Published in v0.3.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.3.0)

- [#52 · feat(library): add explicit personal membership for shared books](https://github.com/HimanshuHD/lumiere-app/issues/52)
- [#53 · feat(discover): add shared book discovery and details](https://github.com/HimanshuHD/lumiere-app/issues/53)

Shared Discovery adds Discover filters and details, personal saves, administrator-curated Featured Picks, and managed categories. The Discover follow-up in [#175](https://github.com/HimanshuHD/lumiere-app/issues/175) shipped through [PR #176](https://github.com/HimanshuHD/lumiere-app/pull/176). See [#53](https://github.com/HimanshuHD/lumiere-app/issues/53) for hosted acceptance and the [production promotion](https://github.com/HimanshuHD/lumiere-app/actions/runs/47256948135) for deployment evidence.

**Completion criteria**

Two accounts discover, save, open, and remove a shared book without duplicate storage or private metadata exposure.

**Completion evidence**

- [x] Delivery issues accepted with linked PR and verification evidence.
- [x] Hosted two-account testing confirmed readers can discover, save, open, and remove a shared book independently without duplicate copies or private metadata exposure.
- [x] Hosted checks confirmed filtered sign-in return, catalog visibility and moderation, and administrator publishing of Featured Picks.
- [x] [Release PR #178](https://github.com/HimanshuHD/lumiere-app/pull/178) shipped production revision `c64f2ce9bb8c2225e6ba7c75e4054aa9d661ee41`, tagged as `v0.3.0`.

[v0.3.1 · Discover and Catalog Fixes](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.3.1) shipped a follow-up to M2.3 with fixes for shared-upload covers, reading progress and library actions, Discover navigation, and catalog EPUB import handling. [Implementation PR #181](https://github.com/HimanshuHD/lumiere-app/pull/181) shipped through [release PR #182](https://github.com/HimanshuHD/lumiere-app/pull/182). See [#180](https://github.com/HimanshuHD/lumiere-app/issues/180) for patch acceptance and the [production promotion](https://github.com/HimanshuHD/lumiere-app/actions/runs/47377833411) for deployment evidence.


### M2.4 - Reading Status

[M2.4 - Reading Status](https://github.com/HimanshuHD/lumiere-app/milestone/7) · **Complete** · [Published in v0.4.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.4.0)

- [#55 · feat(library): unify reading status and migrate legacy lists](https://github.com/HimanshuHD/lumiere-app/issues/55)
- [#56 · feat(ui): introduce the library shell and theme tokens](https://github.com/HimanshuHD/lumiere-app/issues/56)

**Completion criteria**

Collection status transitions and legacy migration pass with a responsive library shell.

**Completion evidence**

- [x] Reading status and legacy migration accepted on [PR #187](https://github.com/HimanshuHD/lumiere-app/pull/187).
- [x] Library shell and theme preferences accepted on [PR #188](https://github.com/HimanshuHD/lumiere-app/pull/188).
- [x] [Release PR #189](https://github.com/HimanshuHD/lumiere-app/pull/189) shipped `276c9d8e4f21c5a7423156e45283100113fca59d` in [production promotion 47525847570](https://github.com/HimanshuHD/lumiere-app/actions/runs/47525847570).
- [x] Record the production smoke test and publish v0.4.0.

Parent for collection and bookmark work · [#35](https://github.com/HimanshuHD/lumiere-app/issues/35)