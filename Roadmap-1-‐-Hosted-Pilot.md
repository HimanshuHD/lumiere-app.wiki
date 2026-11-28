[All roadmaps](Product-Roadmaps) · [Release log](Release-Log)

Next roadmap · [Roadmap 2 - Startup and Library](https://github.com/HimanshuHD/lumiere-app/wiki/Roadmap-2-%E2%80%90-Startup-and-Library)

## Hosted Pilot

[v0.1.0](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.1.0) is the published production baseline for the invitation-only pilot. Backup and restore rehearsal remains deferred in [#81](https://github.com/HimanshuHD/lumiere-app/issues/81).

Released as [v0.1.0-pilot.1](https://github.com/HimanshuHD/lumiere-app/releases/tag/v0.1.0-pilot.1). The public Pages shell uses hash routes and a static OAuth callback. Google sign-in and server-enforced admission protect the pilot.

Prove GitHub Pages with synthetic data, then put the existing library and reader in front of approved pilot accounts.

### M1.1 - Pages Contract

Confirm the owner’s Pages entitlement and intended public shell before connecting live data. Test the proposed /lumiere-app/ base and callback strategy. The existing router expects the host to serve the app for direct clean URLs.

[M1.1 - Pages Contract](https://github.com/HimanshuHD/lumiere-app/milestones/M1.1%20-%20Pages%20Contract) · Internal checkpoint

- [#44 · docs(deploy): decide the Pages hosting and pilot access model](https://github.com/HimanshuHD/lumiere-app/issues/44)
- [#45 · spike(deploy): prove Pages routing and OAuth callback behavior](https://github.com/HimanshuHD/lumiere-app/issues/45)

**Completion criteria**

Approved hosting and admission decisions plus hosted routing evidence.

### M1.2 - Hosted Backend

The pilot reuses the existing hosted Supabase project. Migration history, aggregate data and Storage inventory, and scoped access evidence are recorded in [#46](https://github.com/HimanshuHD/lumiere-app/issues/46). Hosted migrations run before Edge Function deploys. Full schema comparison, representative upgrade, and database and Storage recovery rehearsal are deferred in [#81](https://github.com/HimanshuHD/lumiere-app/issues/81).

[M1.2 - Hosted Backend](https://github.com/HimanshuHD/lumiere-app/milestones/M1.2%20-%20Hosted%20Backend) · Internal checkpoint

- [#46 · chore(db): prepare hosted Supabase schema, storage and recovery](https://github.com/HimanshuHD/lumiere-app/issues/46)
- [#47 · chore(backend): deploy required Edge Functions and pilot feature gates](https://github.com/HimanshuHD/lumiere-app/issues/47)

**Completion criteria**

Hosted schema, storage permissions and required functions pass a preflight on the intended project.

### M1.3 - Pilot Launch

Publish the accepted main baseline first. Connect the pilot build to hosted Supabase only after backend preflight. Scope it to approved accounts, upload, library and reader.

[M1.3 - Pilot Launch](https://github.com/HimanshuHD/lumiere-app/milestones/M1.3%20-%20Pilot%20Launch) · v0.1.0

- [#48 · feat(auth): configure Google sign-in and hosted pilot admission](https://github.com/HimanshuHD/lumiere-app/issues/48)
- [#49 · ci(pages): publish the validated Vite build from GitHub Actions](https://github.com/HimanshuHD/lumiere-app/issues/49)
- [#50 · test(release): validate the hosted pilot and document recovery](https://github.com/HimanshuHD/lumiere-app/issues/50)

**Completion criteria**

Two approved accounts complete hosted sign-in, upload, document access, and resume.

[Deployment runbook](Deployment-Runbook)

Deployment references · [Route contract](https://github.com/HimanshuHD/lumiere-app/blob/main/docs/development/url-navigation.md) · [Supabase deployment notes](https://github.com/HimanshuHD/lumiere-app/blob/main/supabase/SECURITY_DEPLOYMENT.md)