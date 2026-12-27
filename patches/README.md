# SideStore Sign-In Fix Patches

These patches fix Apple GrandSlam sign-in failures in the bundled SideStore inside `LiveContainer+SideStore.ipa`:

- **`-20970`:** Adds `X-Apple-I-Client-Bundle-Id: com.SideStore.SideStore` and `X-Apple-Client-App-Name: SideStore` on `init` / `complete` password requests, and aligns `User-Agent` with the Anisette identity.
- **`-29004`:** Sends placeholder serial `C02000000000` during new Anisette identity provisioning (drops after 2 refusals) and retries with new identities across up to 2 servers (20 attempts each).
- **`503` / bad servers:** Normalizes `<macOS;` to `<Mac OS X;` and skips unreachable or Android-ADI Anisette servers.
- **Safety:** Stops immediately on wrong password, HTTP `429`, `-20970`, `-22411`, `-21668`, or user cancellation. Preserves the existing working `adi.pb` until Apple accepts a replacement.

## Provenance

- **Sign-in fix patches:** [`itzzArshad/livecontainer-sidestore-fix`](https://github.com/itzzArshad/livecontainer-sidestore-fix) (`v1.0.1`)
- **Chinese localization patch (SideStore):** [`coulvo23-lgtm/ipa`](https://github.com/coulvo23-lgtm/ipa) (`SideStore-zh.patch`, plus LiveContainer string updates applied directly in `LiveContainerSwiftUI/` and `Resources/`)
- **Retry logic attribution:** Ported from [`barismd/BariStore`](https://github.com/barismd/BariStore) (MIT, see `../LICENSE-BariStore`)
- **Provisioning serial method:** [`second-light/sidelight`](https://github.com/second-light/sidelight)
- **Target SideStore commit:** `LiveContainer/SideStore` @ `6c257acf15ef95a47759aaf4ff73819d5305d03a`
- **SHA-256:**
  - `SideSign.patch`: `d052efbe4cae4ea095b34dd17a3fa6b83e2960048b440c6a761ade9856828a83`
  - `SideStore.patch`: `4fe71ff48c5244ee3a44af72a52111d758c75811a643b6471317b98d1fa1b6c2`
  - `SideStore-zh.patch`: `3feaa324fbd9e518451c2d012b40bcfbba4cde1735cb826bef0407662dd7c307`
  - `LICENSE-BariStore`: `da2fa7ae75e6dd6283d8db90284dd672ae5388d7172f6cd98d9a3867c013b343`

## Notes

- Both outer LiveContainer and bundled SideStore are localized in Simplified Chinese (`zh-Hans`).
- Build via GitHub Actions (`Xcode - Build` workflow). It applies `SideStore.patch`, `SideSign.patch`, and `SideStore-zh.patch` in order, runs `swift test`, builds patched Chinese `SideStore.ipa`, verifies `SignInFailover` is embedded in `LiveContainer+SideStore.ipa`, and publishes the artifacts and `nightly` release.
