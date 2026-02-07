# Copilot Instructions for docker-bash

## Project Overview
Docker Official Image repository for Bash shell. Manages Dockerfiles for multiple Bash versions (3.0–5.3, plus devel) built on Alpine Linux with automatic patch management and GPG verification.

## Architecture & Key Files

### Central Configuration
- **`versions.json`**: Single source of truth. Maps each bash version to Alpine base version, baseline/patch levels, and commit info for devel version. Edit to add versions or update patch levels.
- **`Dockerfile.template`**: Jinja/Go template processed by `gawk -f .jq-template.awk` for each version. Handles conditional logic for devel (git snapshots) vs releases (GNU FTP downloads), patch application, and GPG verification.

### Generation Pipeline
```
update.sh (main entry point)
  → versions.sh (fetches upstream to update versions.json)
  → apply-templates.sh (generates Dockerfiles from template + versions.json)
```

All individual Dockerfiles in version directories are **generated files** with "DO NOT EDIT DIRECTLY" headers—modify only the template.

### Version Structure
Each bash version directory (e.g., `5.1/`, `devel/`) contains:
- **Dockerfile**: Generated from template. Read-only.
- **docker-entrypoint.sh**: May be copied from root or version-specific. Detects if first arg is bash option/flag; if yes, prepends `bash`. Otherwise executes arg directly.
- **`*.patch` files**: Custom patches (e.g., `alpine3.21.patch` for compat, `alpine-strcpy.patch` for devel). Applied via `patch --strip=0` during Dockerfile execution.

## Developer Workflows

### Adding/Updating a Bash Version
1. Edit `versions.json` to add version or update `patch.version`/`baseline.version`
2. Run `./update.sh` to regenerate all Dockerfiles
3. If Alpine compatibility issues arise, add a patch file to the version directory
4. Test via Docker build

### Development Version ("devel")
Special case in template:
- Fetches git snapshot using commit hash from `versions.json`
- Uses `yq` for XML parsing of git/mirror feeds
- `ENV _BASH_VERSION devel-YYYYMMDD` format (date from last Monday UTC)
- Falls back to https://github.com/tianon/mirror-bash if Savannah git is unavailable

### Updating the Template
After modifying `Dockerfile.template`, run `./apply-templates.sh` to regenerate all versions. Always verify the template generates valid Dockerfiles.

### External Dependencies
- **bashbrew**: Provides `.jq-template.awk` for jq-based templating (downloaded automatically if `$BASHBREW_SCRIPTS` not set)
- **GNU FTP**: Source of Bash releases and official patches
- **Savannah/GitHub**: Source for devel branch snapshots
- **GPG keyserver**: Verifies official Bash sources (key: Chet Ramey `64EA74AB`)

## Patterns & Conventions

- **Patch naming**: Alpine-specific patches are named `alpine<version>.patch` (e.g., `alpine3.21.patch`)
- **Environment variables**: All prefixed with `_BASH_` (underscore) to avoid shadowing Bash internals
- **Error handling**: `set -Eeuo pipefail` throughout all scripts; exit early on failure
- **Build isolation**: Temporary tools installed in `.build-deps` and `.gpg-deps` apk groups; removed after use
- **Reproducibility**: Pin Alpine version in each Dockerfile version to ensure stable builds

## When to Reference Files
- Adding version compatibility fixes → edit template patching section
- Adding new Bash version → update `versions.json` + run `./update.sh`
- Fixing download/verification logic → edit `versions.sh` or Dockerfile.template
- Changing container startup behavior → edit root `docker-entrypoint.sh` (standard, not version-specific)
