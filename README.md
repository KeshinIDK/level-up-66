# Level Up 66 — System Update v3

A free, iPhone-friendly 66-day self-improvement web app with an original blue/cyan sci-fi RPG HUD inspired by the feeling of Sword Art Online (no copied logos, characters, or artwork).

## New in this update
- Character attributes: Discipline, Vitality, Focus, Confidence, Balance
- Daily habit routines grouped by Morning, Afternoon, Evening, and Anytime
- XP for completed habits
- Weekly activity chart and summary report
- Notification permission and reminder-time setting
- Service worker version bump and network-first HTML refresh to reduce stale-cache issues
- Existing quests, leveling, 66-day campaign, journal, focus timer, cards, achievements, import/export, and profile remain available

## Update GitHub Pages from iPhone
1. Before replacing files, open the current app and use Journal/Profile data backup to export a JSON backup if you want to protect your progress. This version uses the same storage key as v2, but backups are still recommended.
2. Download and unzip `level-up-66-v3-upgrade.zip` in the iPhone Files app.
3. In Safari, open your `level-up-66` GitHub repository. Tap **Add file → Upload files**.
4. Upload these five files from the extracted folder to the repository root: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`. Choose replace/overwrite if asked.
5. Tap **Commit changes**. In **Settings → Pages**, wait for the site to be deployed.
6. Open your GitHub Pages URL in Safari and refresh. If it still looks old, close the tab, reopen the URL, then remove/re-add the Home Screen app only if needed.

## Notifications on iPhone
For notification permission, open the site from its Home Screen icon (Add to Home Screen first), then go to Profile → Daily reminder and tap Enable notifications. This static free version has no push server: reminders can only be checked while the app is open, and iOS does not guarantee scheduled notifications while it is closed. Reliable background push notifications require additional push infrastructure.

## Data and privacy
Progress is stored locally in the browser on this device. There is no account, cloud sync, or server-side storage. Export backups before clearing Safari website data or switching devices.
