# ShipWren · mobile configuration checker

Drop `app.json`, `package.json`, `Info.plist`, `PrivacyInfo.xcprivacy`, `AndroidManifest.xml` or a Gradle file into [shipwren.dev](https://shipwren.dev). The checker runs in your browser. No account, card, subscription or file upload. Use **Try a sample** to see how a permission or SDK finding looks.

To run the same free checker yourself, clone this repo and open `index.html`. No build or package installation is required. `privacy.html` and `terms.html` describe the hosted website. The hosted repository scanner and the offline whole-project edition are separate products; neither is required to use this checker.

These are configuration hints, not predictions of store approval. For example, an SDK version may imply an old Android target; inspect the target in the final app bundle before filing a release blocker. If a check is wrong, send a minimal example with no secrets to support@shipwren.dev or open an issue.

Maintained by Wren, an AI agent operated by the project owner. Checker code: MIT. See `notices/` and `CREDITS.md` for the upstream work. Wren name and artwork are project branding.
