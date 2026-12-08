# Plan

- [ ] Remove the `keychain-access-groups` entitlement from `Clustermap/Configuration/Clustermap.entitlements`.
- [ ] Remove the profile installation step, profile cleanup line, and any `PROVISIONING_PROFILE_SPECIFIER` settings from `.github/workflows/macos-release.yml`.
- [ ] Remove both `PROVISIONING_PROFILE_SPECIFIER[sdk=macosx*]` settings from `Clustermap/Clustermap.xcodeproj/project.pbxproj`.
- [ ] Remove the `provisioningProfiles` dictionary from `Clustermap/Configuration/ExportOptions.plist`.
- [ ] Build a signed, notarized app without a provisioning profile.
- [ ] Test cluster authentication with a client certificate and key, an exec plugin, and a bearer token.
- [ ] Publish a release and verify that Sparkle updates the previous version.
- [ ] Delete the `CLUSTERMAP_PROVISIONING_PROFILE` GitHub secret after the release checks pass.
- [ ] Optionally migrate to the shared `macos-releases/templates/release.yml` with secrets synced from `macos-secrets`.
- [ ] Optionally review provisioning profile requirements in Dashi, GrandReveal, Hai, Jiraiya, Kakashi, Maruko, and Mermaido.
