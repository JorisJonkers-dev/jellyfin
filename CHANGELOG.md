# Changelog

## [11.3.2](https://github.com/JorisJonkers-dev/jellyfin/compare/v11.3.1...v11.3.2) (2026-12-30)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#42](https://github.com/JorisJonkers-dev/jellyfin/issues/42)) ([dd1d6c6](https://github.com/JorisJonkers-dev/jellyfin/commit/dd1d6c6eb95f08d283bc471f838c97147d67bb20))

## [11.3.1](https://github.com/JorisJonkers-dev/jellyfin/compare/v11.3.0...v11.3.1) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#39](https://github.com/JorisJonkers-dev/jellyfin/issues/39)) ([e2447ab](https://github.com/JorisJonkers-dev/jellyfin/commit/e2447ab3388ddefa54d69b1b7b08f6063404920a))

## [11.3.0](https://github.com/JorisJonkers-dev/jellyfin/compare/v11.2.0...v11.3.0) (2026-11-10)


### Features

* **deps:** update jellyfin/jellyfin docker tag to v12.4 ([#30](https://github.com/JorisJonkers-dev/jellyfin/issues/30)) ([08ebbb0](https://github.com/JorisJonkers-dev/jellyfin/commit/08ebbb0a8a108d2b9b26ee04ddd7b52724934c36))

## [11.2.0](https://github.com/JorisJonkers-dev/jellyfin/compare/v11.1.0...v11.2.0) (2026-10-30)


### Features

* declare its LAN exposure, so the estate edge renders their routes ([#26](https://github.com/JorisJonkers-dev/jellyfin/issues/26)) ([62e8af3](https://github.com/JorisJonkers-dev/jellyfin/commit/62e8af3acccc33266c4189c02dfe6c8e8eed495c))

## [11.1.0](https://github.com/JorisJonkers-dev/jellyfin/compare/v11.0.0...v11.1.0) (2026-10-26)


### Features

* write each item's .nfo metadata into the media library ([#20](https://github.com/JorisJonkers-dev/jellyfin/issues/20)) ([797495b](https://github.com/JorisJonkers-dev/jellyfin/commit/797495b04161ba9274af49a2e02f9ab888231287))

## [11.0.0](https://github.com/JorisJonkers-dev/jellyfin/compare/v10.12.1...v11.0.0) (2026-10-23)


### ⚠ BREAKING CHANGES

* the first start on 12.3 migrates the database one way; take a fresh jellyfin-config backup before this rolls out.

### Features

* run jellyfin 12.3 ([#15](https://github.com/JorisJonkers-dev/jellyfin/issues/15)) ([b66c19b](https://github.com/JorisJonkers-dev/jellyfin/commit/b66c19b9647610616d40aabaa8a655dc137a0626))

## [10.12.1](https://github.com/JorisJonkers-dev/jellyfin/compare/v10.12.0...v10.12.1) (2026-10-21)


### Miscellaneous Chores

* Renovate alone updates dependencies, so Dependabot's fallback goes ([#13](https://github.com/JorisJonkers-dev/jellyfin/issues/13)) ([4810b06](https://github.com/JorisJonkers-dev/jellyfin/commit/4810b062562ad42ad0c71f03e730c0dd1ea2c5e5))

## [10.12.0](https://github.com/JorisJonkers-dev/jellyfin/compare/v10.11.11...v10.12.0) (2026-10-21)


### Features

* jellyfin releases under its own semver, and its images lock records the upstream version ([#8](https://github.com/JorisJonkers-dev/jellyfin/issues/8)) ([0c42cf7](https://github.com/JorisJonkers-dev/jellyfin/commit/0c42cf7f9cadba11697da24444526a657a83a4f3))
