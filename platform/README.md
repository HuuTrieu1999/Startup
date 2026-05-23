# Platform

Shared capabilities that support multiple products live here.

## Directory Roles
- `packages/` - reusable libraries, UI kits, SDKs, configs, and utilities.
- `services/` - shared deployable services such as auth, billing, notifications, or data pipelines.
- `infra/` - shared infrastructure modules.

Do not put product-specific behavior here unless at least two products depend on it or there is a clear platform ownership reason.
