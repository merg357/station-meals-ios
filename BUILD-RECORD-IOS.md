# station-meals-ios — iOS Build Record

Stage: BUILDING (CI compile-proof GREEN; signed build pending the ASC app record).

## 2026-12-07 (ios-port-push-daily)
- Core verified byte-identical to the shipped Android asset (stage3 src-meals). Bridge audit: no native surface — no Swift bridge needed.
- Project regenerated as Capacitor 7 + SPM, deployment target iOS 15.0, version 1.0 (1).
- Real icon (station-meals listing icon-512 → 1024) + 2 alternate icons baked + branded splash.
- App Store provisioning profile via ASC API: "Station Meals App Store" 9c1159f3-1ae0-46ed-bbd3-86f15bde6ad0 (ACTIVE).
- GitHub repo merg357/station-meals-ios pushed; 7 CI secrets set; compile-proof SUCCESS (47832887517, 47833603577).
- Pricing: FREE, no IAP (Play parity). Next: ASC app record → signed build → TestFlight → listing pack → submit.
