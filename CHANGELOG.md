# Changelog

All notable changes to `@qauth-labs/plugin-google` are recorded here. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The
package has its own version line, separate from QAuth's: 0.x while QAuth's
plugin API is experimental, with a `-rc.N` release candidate before each
release (RELEASING.md).

## [Unreleased]

### Fixed

- The README and the entry for `0.2.0-rc.0` said that without a recent
  `auth_time` a sign-in that must be a new one is always refused.
  They now say who can still finish it (a person whose account has a passkey or
  an authenticator app) and which requests need such a sign-in. Only the text
  changes.

## [0.2.0] - 2026-12-30

The release for QAuth 0.4, on npm's `latest` dist-tag. **Breaking**: QAuth 0.2
and 0.3 do not load it, and QAuth 0.4 does not start with `0.1.0`. The changes
since `0.1.0` are those of
[`0.2.0-rc.0`](https://github.com/qauth-labs/plugin-google/releases/tag/v0.2.0-rc.0),
and the README's
[Move from 0.1.0](https://github.com/qauth-labs/plugin-google/blob/v0.2.0/README.md#move-from-010)
has the steps. Experimental: QAuth loads it only with `PLUGIN_API_ENABLED=true`,
and its plugin API may change before QAuth 1.0.

### Changed

- Nothing but the version since `0.2.0-rc.0`: the code, the plugin SDK
  (`0.4.0`), the AuthMethod contract (`qauth-auth-method/1-rc.1`) and the
  end-to-end suite's QAuth `0.4.0` images are the same.

### Known limits

- Not tried with a real Google account: the end-to-end suite runs against a
  mock. That holds for a plain sign-in, `prompt=login` and `max_age` alike.

## [0.2.0-rc.0]

For QAuth 0.4. A realm keeps its configuration, and nothing changes at Google;
the README's "Move from 0.1.0" has the steps.

### Added

- `qauth-plugin.json`, the manifest QAuth 0.4 reads before any of the plugin's
  code. The build writes it from the compiled package, and CI checks that the
  tarball holds it.

### Changed

- **Breaking**: the package needs QAuth 0.4. It is written against the
  AuthMethod contract `qauth-auth-method/1-rc.1` and depends on
  `@qauth-labs/plugin-sdk` `0.4.0`; QAuth 0.2 and 0.3 do not load it.
- Where an application asks for a new sign-in (`prompt=login`, `max_age`), the
  request to Google carries `max_age=0` and asks for `auth_time`, without
  `prompt=login`, which Google's documentation does not list. Google sends
  `auth_time` only once **Session age claims** is on for the app; without it a
  person is asked for their account's passkey or authenticator app instead,
  and one whose account has neither is refused.
- The end-to-end suite runs QAuth's released `0.4.0` images and signs in
  through the Interaction API. It also checks a sign-in that must be a new
  one.
- TypeScript 7, and current Vitest, Oxlint and Oxfmt.

## [0.1.0] - 2026-11-12

The first release, on npm's `latest` dist-tag. Experimental: QAuth loads it
only with `PLUGIN_API_ENABLED=true`, and its plugin API may change before
QAuth 1.0.

### Changed

- Nothing but the version: the code, the plugin SDK (`0.2.3`), the
  AuthMethod contract (`qauth-auth-method/1-rc.0`) and the end-to-end
  suite's QAuth `0.2.3` images are those of `0.1.0-rc.0`.

## [0.1.0-rc.0]

The first release candidate. Experimental: QAuth loads it only with
`PLUGIN_API_ENABLED=true`, and its plugin API may change before QAuth 1.0.

### Added

- Sign-in with Google as a QAuth upstream OpenID Connect preset (contract
  `qauth-auth-method/1-rc.0`), for QAuth 0.2.3 and later on the 0.2 line:
  the package exports `upstreamOidcPreset`, and QAuth's own OpenID Connect
  client builds the sign-in method from it and runs the protocol. It depends
  only on `@qauth-labs/plugin-sdk` `0.2.3`, with `zod` as a peer.
- Google's issuer, `https://accounts.google.com`, by discovery; its four
  origins (`accounts.google.com`, `oauth2.googleapis.com`,
  `www.googleapis.com`, `openidconnect.googleapis.com`), off which no
  endpoint is called; the scopes `openid email profile`; the client secret in
  the token request's body (`client_secret_post`); RS256 ID tokens. The
  callback is `/upstream/google/callback`; `googleRedirectUri` builds the
  redirect URI to register at Google.
- A realm's admin sets the client id and the client secret, which the config
  schema marks write-only, and nothing else.
- The account is Google's `sub`. The email is a verified attribute only when
  `email_verified` is the boolean `true` and Google hosts the address (a
  Gmail address, or a Workspace account with `hd`); `name`, `given_name`,
  `family_name`, `locale` and `hd` are unverified attributes, and `hd`
  restricts nothing. The sign-in pages show the name Google and no logo.
- CI with the plugin SDK's preset kit, and an end-to-end suite that runs
  QAuth's released `0.2.3` server and migration-runner images, pinned by
  digest, with the plugin installed, against a mock Google at Google's own
  host names.
- A release workflow that stages the package on npm through trusted
  publishing, for a maintainer's approval with 2FA.

[Unreleased]: https://github.com/qauth-labs/plugin-google/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/qauth-labs/plugin-google/compare/v0.2.0-rc.0...v0.2.0
[0.2.0-rc.0]: https://github.com/qauth-labs/plugin-google/compare/v0.1.0...v0.2.0-rc.0
[0.1.0]: https://github.com/qauth-labs/plugin-google/compare/v0.1.0-rc.0...v0.1.0
[0.1.0-rc.0]: https://github.com/qauth-labs/plugin-google/releases/tag/v0.1.0-rc.0
