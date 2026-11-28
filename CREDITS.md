# Credits

This scanner is our own code. Several rules, thresholds and lists were learned from the open-source projects below; where we reused a list or a pattern, it is noted. All of them are MIT-licensed or Apache-2.0, and their copyright notices apply to the parts we adapted.

| Project | License | What we took |
| --- | --- | --- |
| [RevylAI/greenlight](https://github.com/RevylAI/greenlight) | MIT, © RevylAI | Foreground-service type → permission map; debuggable, cleartext and Play Billing Library checks; UIWebView and private-selector patterns; tracking-SDK list; extra required-reason API symbols (`stat` family, `KERN_BOOTTIME`, `volumeTotalCapacity`) |
| [dabodamjan/app-store-rejection-checker](https://github.com/dabodamjan/app-store-rejection-checker) | MIT, © 2026 Damjan Dabo | 2.5.19 reading (Oct 16, 2026 revision); privacy-manifest tracking consistency (`NSPrivacyTracking` vs domains and SDKs); export-compliance wording (OS crypto is exempt); 4.8 wording ("a privacy-protecting login option", not only Sign in with Apple) |
| [crasowas/app_privacy_manifest_fixer](https://github.com/crasowas/app_privacy_manifest_fixer) | MIT | Cross-check of approved reason codes per category |
| [Tthanh2k6/expo-build-doctor](https://github.com/Tthanh2k6/expo-build-doctor) | MIT | Idea for the EAS production-APK and empty-usage-string checks |
| [Wooder/ios_17_required_reason_api_scanner](https://github.com/Wooder/ios_17_required_reason_api_scanner) | MIT | Required-reason API symbol list (cross-check) |

Not used: [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) is published under the OpenRoots Agent License, which needs a separate licence for some uses; we read it for orientation only and copied nothing from it.

Reason codes and guideline text are from Apple's and Google's published documentation.
