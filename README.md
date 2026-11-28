# TSETMC Combined Platform

Integration workspace for `tsetmc_site` and isolated collectors from `tsetmc_holders`.

## Source repositories
- https://github.com/ITMAhDIK/tsetmc_site
- https://github.com/ITMAhDIK/tsetmc_holders

## Current status
This repository is an integration workspace, not a production-certified merged application yet. Source repositories remain unchanged.

The `tsetmc_holders` repository's default branch currently exposes a partial extraction plus a ZIP archive. The archive has not been imported because the available GitHub connector cannot read binary ZIP content. Importing only the visible extracted fragments and claiming a full merge would be misleading and could omit important dependencies.

## Integration requirements
1. Import the complete, verified source trees.
2. Keep exchange collectors isolated from the existing equity ownership/portfolio services.
3. Add explicit database migrations, configuration, runtime wiring, and regression tests.
4. Run unit and integration tests before production deployment.
