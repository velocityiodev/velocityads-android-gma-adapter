# Changelog

## [0.15.0.0] - Unreleased

### Changed

* Interstitial and rewarded ads no longer destroy the Velocity ad when a show fails. They release it when the ad is dismissed, so a failed show that still opened the ad surface closes normally. Google is not sent `onAdClosed` after `onAdFailedToShow`.

## [0.14.0.0] - 2026-12-14

### Changed

* Wraps Velocity Ads Android SDK 0.14.0.

## [0.13.0.0] - 2026-11-22

### Changed

* Wraps Velocity Ads Android SDK 0.13.0.

## [0.12.0.0] - 2026-11-09

### Changed

* Wraps Velocity Ads Android SDK 0.12.0.

## [0.11.0.0] - 2026-10-04

### Changed

* Wraps Velocity Ads Android SDK 0.11.0.

## [0.10.1.0] - 2026-09-17

### Added

* Initial release of the Velocity Ads Google Mobile Ads (AdMob / Ad Manager) custom event adapter for Android.
* Supported ad formats: interstitial, rewarded, and banner — the banner format also serves MREC, leaderboard, and adaptive banner sizes.
* Wraps Velocity Ads Android SDK 0.10.1.
* Supports Google Mobile Ads SDK 25.x.
* Requires Android API 24 or later.
