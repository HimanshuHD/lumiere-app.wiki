# Deployment Runbook

[Hosted Pilot roadmap](Roadmap-1-Hosted-Pilot) · [Release log](Release-Log) · [Home](Home)

## Deployment record

- Pages URL and verified routing mode
- Approved frontend commit and Actions run
- Hosted Supabase project reference, applied migrations, and deployed function versions
- Supported sign-in and pilot admission paths
- Current feature gates and their owners

## Release procedure

1. Confirm the intended target, migration/function order, and compatibility with the previous frontend.
2. Apply the verified backend changes and publish the approved Pages artifact.
3. Check sign-in, direct reader link, upload and access with two controlled accounts.
4. Record the accepted run and tag in the release log.

## Recovery procedure

- Record how to pause the pilot and redeploy the last compatible frontend.
- Record which functions can be redeployed and the compatible schema versions.
- Record the database recovery method and the separate mechanism for recovering Storage files.
- Link the hosted smoke test and disposable-target recovery rehearsal from DEP-07 once filed.

## Release tags and deployment evidence

- For a regular release, tag the exact commit recorded in `pages-state/manifest.json` under `production.sha` after the production smoke test.
- For a staging release candidate, tag the accepted `staging.sha` and mark the GitHub release as a prerelease. Link the staging promotion run in the notes.
- Record the tag, deployed SHA, and Actions run together. The live and staging URLs follow deployments, while release tags identify fixed revisions.
- See the [Pages promotion guide](https://github.com/HimanshuHD/lumiere-app/blob/staging/docs/development/pages-promotion.md) for preview verification, sign-off, and promotion.