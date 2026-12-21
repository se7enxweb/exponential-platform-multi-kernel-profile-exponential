# Exponential Platform Multi-Kernel profile: exponential

Profile for Exponential installations as targets of the Exponential Platform Multi-Kernel bundle: run an Exponential 6 site or another platform line behind a newer platform, with signed identity, namespaced cache tags, one purge and conformance checks, from DXP 2.5 to 6.x.

`se7enxweb/exponential-platform-multi-kernel-profile-exponential` describes Exponential installations as targets (DXP, Nexus and Legacy, lines 2.5 to 6.x; proxy only) for the Exponential
Platform Multi-Kernel Bridge (MKB, decision 54):

- `versions`: the upstream versions and their lifecycle (`supported`, `deprecated`, `removed`);
  `kernel:doctor` warns on a deprecated version and fails on a removed or unlisted one;
- `transport`: how the upstream is reached (FastCGI front controllers or HTTP) and the PHP floor
  for its pool;
- `conformance`: the probes `exponential:kernel:conformance <instance>` runs through the platform's
  own proxy path, plus the bridge's rules (correlation id, no hop-by-hop headers, cookies scoped to
  the public path, no internal redirects, a missing page stays a 404) and a p95 budget;
- `last_conformance`: the result of the latest weekly run, read by `kernel:doctor`.

> **Status:** released as `1.0.0.0` (2026-12-21; later fixes count the last position, `1.0.0.1`); the
> branch head is on Packagist as `1.x-dev`. Branch `1.x`: profile
> schema 1. Profiles describe the upstream, so one branch serves every platform line.

The package type is `exponential-mkb-profile`; the bundle finds installed profiles through
Composer's installed.json. Nothing here depends on the upstream itself.

## Install

```bash
composer require se7enxweb/exponential-platform-multi-kernel-profile-exponential:~1.0.0.0
```

Usually not needed by hand: the exponential profile has no bridge: `exponential:kernel:add exponential` uses it directly. It is on Packagist as `1.0.0.0`.

## Upgrade notes

Schema 1 is the only schema; a profile written for it keeps validating.
New optional keys (`conformance.missing_path`) do not change the schema version.

## Checks

```bash
composer update
php bin/validate-profile          # profile.yaml against profile.schema.json
php bin/check-upstream <source>   # the current upstream release against the version matrix
```

The weekly workflow runs the upstream check every Monday and opens an issue when a new upstream
major is not in the matrix yet.

## Code quality

The scripts in `bin/` pass PHPStan level 8 and the Symfony coding standard, both in CI.

## License

GPL-2.0-or-later. See `LICENSE`.

## Platform targets

`profile.yaml` describes Exponential (Legacy) targets. `platform.yaml` describes Exponential Platform
installations (DXP and Nexus) as targets of another platform; run it with
`bin/console exponential:kernel:conformance <instance> --profile-file=vendor/se7enxweb/exponential-platform-multi-kernel-profile-exponential/platform.yaml`.
