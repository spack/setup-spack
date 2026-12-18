# Changelog

## v3.1.1

- Default to Spack `releases/v1.2` and packages `v2026.10.1`: the v3 series supports Spack 1.0 to
  1.2. Use v4 for Spack 1.3 and later.
- The default build cache is now built with Spack 1.3 or later, which Spack 1.2 and earlier cannot
  read; Spack warns and builds from source.

## v3.1.0

- Added `config_path` input to use a directory of Spack configuration files as the user scope
  (sets `SPACK_CONFIG_HOME` and `SPACK_USER_CONFIG_PATH`)
- `SPACK_ROOT` is now set for all steps, and in the `spack-bash` shell (#25)
- `spack-bash` and `spack-sh` now work in steps with a different `working-directory`
- The action's own configuration is written to the site scope explicitly
- Inputs are passed to shell scripts through environment variables instead of template expansion
- Checkouts of Spack and the packages repository no longer persist the GitHub token
- Bumped `actions/checkout` to v7.0.1

## v3.0.0

- **BREAKING**: Renamed `ref` input to `spack_ref` for clarity
- **BREAKING**: Renamed `repository` input to `spack_repository` for consistency
- **BREAKING**: Renamed `path` input to `spack_path` for consistency
- Support Spack v1.x with separate `spack/spack` and `spack/spack-packages` repositories
- Added new inputs: `packages_ref`, `packages_repository`, and `packages_path`
- Automatically clones and configures the packages repository using `spack repo set`
- Removed support for Spack v0.x

## v2.1.1

- For Spack `v0.22.0.dev0` and higher `spack install` without further flags can
  install prebuilt binaries from the build cache without erroring about missing
  signatures on the binaries. The default build cache is marked as "unsigned".
- Disable `/etc/spack` and `~/.spack` config files, only use `$spack/etc`

## v2.1.0

- Support shell aware commands like `spack env activate` and `spack load` in the `spack-bash`
  and `spack-sh` shells.

## v2.0.0

- Enable build cache from https://github.com/spack/github-actions-buildcache
- Enable color output by default
- Remove custom bootstrapped binaries for clingo
- Remove option for choosing the concretizer
