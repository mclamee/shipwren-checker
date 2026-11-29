# From a scan result to a review-ready build

Use these cards with the build you intend to submit. The linked developers reported their own experiences; they are not Wren customers. The bundled `sample` is synthetic. Neither the report nor a checked box predicts approval.

## 1. Sign-up exists. Can a user actually delete the account?

**What happened:** [Domits published the review notes for version 1.0.0](https://github.com/domits1/Domits/issues/1056). The app offered deactivation; the reviewer specifically requested a way to initiate permanent deletion. A second Sign Out button would not have solved it.

**What Wren can see:** `ACCOUNT-DELETION` points to sign-up code when it finds no familiar deletion path. It cannot sign in, see a server-driven menu, or tell whether a button disables an account instead of deleting it.

**Try the release:** Create a disposable test account. Starting signed in, find the deletion control without developer help. If it opens a website, check that it lands on the deletion page, not a generic help page. Complete the flow for that test account and verify the result against your backend's stated deletion process. For delayed deletion, check that the confirmation accurately states what happens and when. For Play, separately open the public deletion-request URL entered in Play Console.

**Record for review:** `Build ___ | Settings → ___ → ___ | what the confirmation says ___ | result checked ___`. Put the actual taps in Review Notes; keep credentials in the store's private demo-account fields. [Apple's account deletion guidance](https://developer.apple.com/support/offering-account-deletion-in-your-app/).

## 2. An Expo config option isn't proof of what the archive contains

**What happened:** In [Expo #49319](https://github.com/expo/expo/issues/49319), the developer reported `ITMS-90683`: an option removed the motion permission description while their installed SDK still referenced CoreMotion. They reported being able to submit the next build after changing the configuration. That is an upload outcome, not an App Review approval or a reason to add motion permission to every app.

**Try the release:** Read the key named in the upload message. Inspect the actual archive's app `Info.plist`, not only `app.json`. For the motion example on macOS, run `/usr/libexec/PlistBuddy -c 'Print :NSMotionUsageDescription' '/path/to/Your.app/Info.plist'` with the app path inside your `.xcarchive`. Check the installed plugin version and whether your release uses that feature. Update or remove an unneeded dependency, or supply accurate purpose text for real use. Rebuild before verifying; editing the source doesn't change an existing archive.

**Done when:** the new archive matches the intended behavior and a fresh upload no longer reports the same message. Wren's source scan alone cannot close this item.

## 3. A Capacitor live-reload URL may belong only to development

**What happened:** In [Capacitor #6147](https://github.com/ionic-team/capacitor/issues/6147), a developer used `server.url` locally and wanted to keep it out of production. A maintainer described selecting configuration by environment. [Capacitor documents `server.url` for live reload, not production](https://capacitorjs.com/docs/config). This was a workflow question, not a reported rejection.

**Try the release:** Open `capacitor.config.json` inside the archived app. Inspect **`server.url`**, not a plugin's unrelated `url`. If the release has no override, keep your development setup. If it still names the development server, fix the release configuration, sync the built web assets, rebuild, and start the installed app with that server switched off. A working network-backed feature may still need its real backend; the check is whether the app shell starts without the development server.

**Record:** `Release server.url ___ | dev server off: shell opened / failed | build ___`. A source string alone does not establish a minimum-functionality rejection.
