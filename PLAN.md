# Clustermap plan

## Goal

- Release without a per-app provisioning profile, like the newer apps.

## Why it should work

- A Developer ID app only needs a profile for restricted entitlements.
- The only one here is `com.apple.security.keychain-access-groups`.
- No code uses that group:
  - There are no `SecItem` calls.
  - Client certificates are imported in memory only (`IdentityService.swift`).
  - The one keychain read, `SecIdentityCreateWithCertificate`, searches the user's normal keychains.

## Steps

- [ ] Remove `keychain-access-groups` from `Clustermap/Configuration/Clustermap.entitlements`.
- [ ] In `.github/workflows/macos-release.yml`, remove:
  - the "Install Provisioning Profile" step,
  - the profile cleanup line near the end,
  - any `PROVISIONING_PROFILE_SPECIFIER` build setting or export option.
- [ ] In `Clustermap/Clustermap.xcodeproj/project.pbxproj`, remove both `"PROVISIONING_PROFILE_SPECIFIER[sdk=macosx*]" = Clustermap;` lines.
- [ ] In `Clustermap/Configuration/ExportOptions.plist`, remove the `provisioningProfiles` key and its dict.
- [ ] Build a signed, notarized app and test:
  - a cluster with a client certificate and key in the kubeconfig,
  - a cluster with an exec plugin (for example `aws eks get-token`),
  - a cluster with a bearer token.
- [ ] Release one version and confirm the Sparkle update installs over the previous one.
- [ ] Delete the `CLUSTERMAP_PROVISIONING_PROFILE` secret.

## Later, optional

- [ ] Move to the shared `macos-releases/templates/release.yml`, with secrets synced from `macos-secrets`.
- [ ] Apply the same check to the other apps that still use a profile: Dashi, GrandReveal, Hai, Jiraiya, Kakashi, Maruko, Mermaido.

## Not planned

- Switching to the `kubectl` binary for authentication.
  - It is not needed to drop the profile.
  - It would add a required install and make refreshes slower.
