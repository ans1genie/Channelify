# Open actions

Things someone has to do in this repo. Tick them when done; keep the list short.

- [ ] **Load the AdMob app ID from Remote Config (owner goal, 2026-12-08).** Today the app ID is fixed in
  `AndroidManifest.xml` (`com.google.android.gms.ads.APPLICATION_ID`), so changing it needs a release. Once ads-kit's
  `admob-nextgen` adapter exists (ads-kit `docs/ACTIONS.md`): depend on `admob-nextgen` instead of `admob` (or move from
  the app's own ads code to ads-kit first), remove the manifest meta-data and the `admobAppId` placeholder, put the real
  app ID in Remote Config `android_app` → `ads.networks.admob.appId` next to the units, keep Google's test app ID in the
  bundled defaults, test on a phone (consent first, test ads load), and release as the next update.
