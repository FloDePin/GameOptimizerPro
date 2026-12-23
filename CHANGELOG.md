# Changelog

All notable changes to GameOptimizerPro (the PowerShell edition), newest first. The round-by-round logs are folded — click to open.

**Version numbers** — the third number counts fixes and tweaks for new Windows builds (1.2.1, 1.2.2, …), the second one a bigger update. The bigger next step is GameOptimizerPro v2, a separate project. 1.2.1 – 1.2.3 were first published as 1.3 – 1.5 and renumbered on 2026-10-30; nothing else changed.

---

## [1.3.9] — 2026-12-23

One fix. Nothing about the tweaks changed: 103 tweaks, presets 16 / 64 / 80.

- **Snapshot & compare works again** — when the app was started with the one-line installer, *Take snapshot* on the dashboard recorded 0 tweaks and *Compare* always said that nothing had changed. Both now check every tweak. An empty snapshot saved by an older version is ignored — just take a new one.

<details>
<summary><b>Development log — 1.3.9</b></summary>

- **Cause** — the two buttons could not see the tweak list when the installer starts the app (a PowerShell scope rule); started directly as a file they worked. A new test checks every button of this kind, and the app test now demands a full snapshot and finds a made-up change.
- **While *Apply* or *Revert* is running** — both buttons do nothing.

</details>

---

## [1.3.8] — 2026-12-22

Corrected texts and new pictures. Nothing about the tweaks changed: 103 tweaks, presets 16 / 64 / 80.

- **What can be undone** — the README and the line under *Tweaks* said that every tweak can be undone. That is true for every setting, but not for the ten one-time cleanups: deleted files stay deleted. Both say so now, also the cards under *Backups & Log*.
- **README** — explains the two numbers (103 tweaks, 93 with a live status, the other ten are the cleanups). It also names what was missing: *Aggressive* turns off sleep, the search index and the lock screen, the ping test uses the network when you click it, OneDrive comes back through its installer and Recall through the Windows Features.
- **New pictures** — all screenshots now show the current version.
- **Two small fixes** — the line under the dashboard score counts the ten one-time actions too (it added up to 93, not 103), and *Load a list …* does nothing while an *Apply* or *Revert* is running.

<details>
<summary><b>Development log — 1.3.8</b></summary>

- **Pictures** — made by the offscreen test with example paths instead of real ones. The release check refuses a picture that didn't come from there or is more than three versions old.
- **Smaller corrections** — the BIOS Guide has 15 platforms and a general list (the README counted 16), and not every *Deep Clean* cleanup reports the MB it freed.

</details>

---

## [1.3.7] — 2026-12-22

Fixes from two more audits: *Apply* and *Revert* check their own work and keep better track of what was changed. No new tweaks, nothing removed: 103 tweaks, presets 16 / 64 / 80.

- **Revert checks the result** — after *Revert* the app reads every status again and names what Windows still reports as active. Those stay recorded, with your earlier value, so you can try again.
- **Nothing gets lost from the record** — a tweak is noted before it runs, so *Revert all* also knows one that broke halfway. If the list can't be saved, the app asks before it changes anything. *Re-apply* from the question at the start now runs like a normal *Apply*.
- **Ultimate Performance plan and DNS** — the plan now also gets the power tweaks you had applied before. Switching from Cloudflare to Google DNS no longer brings up a question at every start.
- **More of your own values come back** — folder views, sound scheme, visual effects, network adapter settings, TCP auto-tuning, audio enhancements per device and the write cache setting of each drive. Changes made with an older version have no such note.
- **More careful cleanups** — *Clean Temp Files* only touches folders that look like temp folders and keeps files from the last 24 hours. The Windows Update cache is only deleted once the update service has stopped.
- **OneDrive asks first** — with a signed-in account the app says what gets cut off (files that are only online, Desktop or Documents inside OneDrive) and lets you keep OneDrive.
- **Less waiting for good** — stopping services, the restore point, app removals and a few Windows queries now have a time limit.
- **Better hints** — memory integrity is no longer shown as a warning (Riot Vanguard can require it). On Ryzen 9 X3D processors with two CCDs the presets leave the Game Bar alone. *Disable Automatic Windows Updates* is greyed out on Home.

<details>
<summary><b>Development log — 1.3.7</b></summary>

- **Half-applied tweaks** — the record marks a tweak as started before its action runs. What breaks, or is not in effect afterwards, is kept for *Revert all* only.
- **Revert** — a status check follows; the own-value notes of what is still active are put back. Reserved storage, memory compression, boot timer and LSO report a failed revert instead of only logging it. What was your own setting before, or is part of the Ultimate plan, counts as set back. A revert that Windows only took in part (also a telemetry task, a network adapter or a battery value) no longer counts as done, and a failed one brings no question about it at the next start.
- **Save first, then change** — DNS servers, *HAGS* and the Services Manager stop if the earlier value can't be saved.
- **Svchost** — without a RAM size from Windows nothing is written (it wrote 0 before).
- **Record file** — written next to its place and swapped in with one step, the version before is kept as `.bak`; a file that is held by another program is never taken for an empty one. The new file is on the disk before the swap, one that only holds NUL characters (power loss) counts as empty, and a tweak from an older record is not listed twice.
- **Power tweaks and the Ultimate plan** — the recorded ones are written into the new plan as well; its "never" wins over an earlier 15-minute display timeout. A plan that can't be created is reported.
- **Two DNS tweaks** — applying one drops the other from the record.
- **Temp files** — a `%TEMP%` that points to a drive root or a folder with other files is left alone and reported; files younger than 24 hours stay, also in `Windows\Temp` with *Clean System Logs & Crash Dumps*. The folder's name has to say temp (*Templates* or *Attempt* don't count).
- **Memory integrity** — neutral in the dashboard in both states, with a word on anti-cheats that require it.
- **Question at the start** — *Re-apply* uses the normal *Apply* (backup, checks, result; restore point where apps are removed). *No* keeps these tweaks for *Revert all* without asking again.
- **Errors are errors** — *Disable Memory Compression*, *Disable Reserved Storage* and *Run Disk Cleanup* count as failed when Windows refuses.
- **Registry backup** — says when the drives' own settings are missing, and now includes the IPv6 parameters and OneDrive's Explorer entry.
- **Time limits** — services 30 seconds, restore point 5 minutes, app removals 20 minutes, `ipconfig /renew` 1 minute, live monitor queries 5 seconds; a broken ping test shows *no result* and the button works again. While the Services Manager works, its buttons are locked and it can't be closed. The page file is only changed when Windows answers.
- **Hosts file** — written beside the file and swapped in; a UTF-8 or UTF-16 mark, the line ends and every other line stay byte for byte.
- **Own values** — TCP auto-tuning, *Energy-Efficient Ethernet*, *Interrupt Moderation*, visual effects, sound scheme, audio enhancements and a battery value in the power plans are noted before the change.
- **Remove OneDrive** — the setup only starts from folders that need admin rights to write; if OneDrive is still there afterwards, its settings stay and the tweak reports it.
- **Write cache** — only drives that are clearly inside the PC (NVMe, SATA, SAS, ATA, RAID), so a USB case that calls itself SCSI is left alone.
- **Copilot and Game Bar** — only Microsoft's Copilot packages are removed; without an answer from Windows the Game Bar links are not touched.
- **Restart question** — says to save your work first: open programs are closed without asking. *No* is preselected.
- **LSO** — only the connected network cards; VPN and Hyper-V adapters stay.
- **Startup Manager** — several startup tasks of one Store app each have their own row again.
- **Start lines** — the app and the installer start PowerShell by its full path, without `-WindowStyle Hidden` in the argument line (the window is hidden by the start itself); Explorer and Notepad are opened the same way. The drive row uses your system drive. The CI workflow pins `actions/checkout` to a commit.
- **Old backups** — the newest 20 and the very first one are kept.
- **Restore Classic Right-Click Menu** — the description and the questions say that Explorer restarts right away.
- **Folder views** — copied before they are deleted, *Revert* brings them back after signing out. If the views can't be reset, the copy is kept.
- **Retired values** — the GPU timeout values are only removed with this app's own record; ECN and TCP timestamps are no longer touched.
- **Windows Home** — *Disable Automatic Windows Updates* needs Pro (Microsoft's policy list).
- **Game Bar on X3D** — Ryzen 9 7900X3D, 7950X3D, 9900X3D, 9950X3D and the HX3D laptop chips: AMD's driver recognizes games through it. *Remove Xbox Apps* says so too.
- **Cleanup details** — a folder is only deleted once it is empty, so a file added meanwhile stays; sizes are not measured through linked folders; the update service only starts again if it was running. Folders that stay keep their hidden or system mark.
- **Tests** — 41 new scenarios on both test PCs and new unit tests with the real *Apply* and *Revert* handlers, the record, the hosts file, the backup and the time limits. The real system unchanged.

</details>

---

## [1.3.6] — 2026-12-17

The dashboard now shows, with an NVIDIA graphics card, whether G-Sync, V-Sync and the frame rate limit in the driver fit the main monitor. Shown only: no button, no tweak, nothing is written. No new tweaks, nothing removed: 103 tweaks, presets 16 / 64 / 80.

- **G-Sync row on the dashboard** — with G-Sync the measured setup is V-Sync *On* in the driver (off in the game) and a limit at least 3 FPS below the refresh rate (165 Hz → 162 FPS at most). The row says if it fits, what doesn't and which value fits, or that the monitor can do G-Sync but it is off. A lower limit is your choice; games with Reflex limit themselves. It gives no extra FPS — a picture without tearing and lower latency. Change it in the NVIDIA App under *Graphics → Global settings*.

<details>
<summary><b>Development log — 1.3.6</b></summary>

- **How it is read** — through NVAPI, NVIDIA's public interface (github.com/NVIDIA/nvapi, MIT): `nvapi64.dll` by full path from System32, only Get functions (display id, VRR info, the global driver profile). Ids, setting values and structure sizes checked against NVIDIA's headers. The driver keeps these settings in its own profile database, which is why 1.2.1 removed the registry tweaks — none of them comes back.
- **Rule** — Blur Busters, *G-SYNC 101: Optimal G-SYNC Settings & Conclusion*. Adaptive V-Sync and "up to the game" don't count as *On*.
- **Main monitor** — the refresh rate comes from Windows for exactly that monitor (`EnumDisplaySettingsW`), not from the graphics card. A main monitor on another GPU, no driver, an old one (VRR info since R525) or any error: no row, no message.
- **Start** — compiled and read on a background thread once the window is on screen; about 0.2 s there, nothing before the window shows. Not in the score, presets, *Verify*, drift or *Revert all*.
- **Tests** — 17 unit tests with made-up driver values (the four looks, adaptive V-Sync, limit 1 FPS too high, short answers) and one that fails if the C# part ever looks up a function that could write; the real window shows all looks in EN and DE.

</details>

---

## [1.3.5] — 2026-12-13

*Revert* now also brings back services, tasks, the location setting and boot values exactly as they were. No new tweaks, nothing removed: 103 tweaks, presets 16 / 64 / 80.

- **What was off before stays off** — if you had already switched something off yourself, *Revert* could switch it on again. The app now notes the state before it changes anything, for these tweaks: *Disable Telemetry & Data Collection* (services and the level chosen in the Settings app), *Disable Scheduled Telemetry Tasks*, *Disable Location Tracking*, *Disable Prefetch & Superfetch* and *Disable Windows Search Indexing*. Tweaks you applied with an older version have no such note and go back to the Windows default as before.
- **Boot values set by hand come back** — *Disable Dynamic Tick (bcdedit)* used to remove all three timer values on *Revert*, even ones you had set yourself.
- **Safer cleanups on older Windows versions** — before the app cleans a folder every user may write to (`Windows\Temp`, the shared error reports), it switches on a Windows protection against redirected folders. Where Windows doesn't have that protection, these folders are now left alone. Your own temp folder is still cleaned.
- **Installer** — it only clears its own old folders in `Windows\Temp` if an administrator process made them.

<details>
<summary><b>Development log — 1.3.5</b></summary>

- **States before** — one text value per tweak in `HKLM\SOFTWARE\GameOptimizerPro` (start type and whether the service was running, task on or off, registry value, boot value), written before the change. The first note wins, and if it can't be written the tweak stops without changing anything. A tweak that is in the app's record without a note was applied by 1.3.4 or older: what it had switched off is not mistaken for the user's own setting.
- **Telemetry tasks** — *PcaPatchDbTask* and *StartupAppTask*, which only 1.2.6 – 1.3 switched off, are now switched on by *Revert* only where such a version may have done it.
- **Boot values** — if `bcdedit` can't read the boot settings, the tweak stops before it changes anything; a refused *Revert* is reported and keeps the note.
- **Cleanups** — `%TEMP%` given as a short 8.3 path is recognised as the user's own folder. `SoftwareDistribution`, `Logs`, `Minidump` and `Prefetch` can only be written to by administrators and are cleaned as before.
- **Installer** — the old folders are recognised by their owner (Administrators or SYSTEM), no longer by the account name: a program without admin rights under the same account could have made one, too.
- **Tests** — 9 new scenarios on both test PCs (off before, stock, applied by 1.3.4, refused notes, no RedirectionGuard) and a unit test for the installer's clean-up. The real system unchanged.

</details>

---

## [1.3.4] — 2026-12-13

Fixes from a fifth audit: *Revert* brings back your own values, and two tweaks that no longer do anything are gone. 103 tweaks, presets 16 / 64 / 80.

- **Start from PowerShell 7** — the one-liner run in a PowerShell 7 opened as administrator didn't start the app on PCs where Windows blocks scripts, which is the default. Fixed. Windows PowerShell was never affected.
- **Revert brings back your own values** — until now some tweaks went back to the Windows default even if you had set something yourself. The app now notes these before it changes them: a page file size set by hand, the power plan that was active and the times and CPU values in your power plans, and which network adapters had *Large Send Offload* on. Tweaks you applied with an older version have no such note and go back to the Windows default as before.
- **Network adapters** — *Revert* also reaches an adapter that isn't connected right now, and leaves a power-saving value alone that came from the network driver.
- **Your own Ultimate Performance plans stay** — the tweak used to change or delete other plans of that name. It now creates its own, and *Revert* removes that one again.
- **No more question about "ms-gamingoverlay"** — after *Remove Xbox Apps*, Windows could ask for an app to open such a link when a game started. Those links now lead nowhere. If you removed the Xbox apps with an older version, the app offers to apply the tweak again at the next start: that adds the fix. Use *Revert selected* on it before you reinstall the Game Bar.
- **The registry backup is checked** — if it can't be saved completely (a full drive, for example), the app says what is missing and asks before it changes anything. Until now it said "saved" either way.
- **Honest count after *Apply*** — tweaks this PC has no setting for (a network adapter without that option, for example) are listed separately and no longer count as applied.
- **Removed: *Disable Store Recommended Search Results*** — the Microsoft Store now uses a new database file, so locking the old one has no effect. **Removed: *Prevent Device Companion Apps*** — Microsoft shut down the service behind it in May 2025. Already applied? Both are harmless leftovers; *Revert all* cleans them up.

<details>
<summary><b>Development log — 1.3.4</b></summary>

- **PowerShell 7** — a process started with `Start-Process` inherits PowerShell 7's `PSModulePath`. Windows PowerShell then finds PowerShell 7's `Microsoft.PowerShell.Security` first and can't load it, so `Set-ExecutionPolicy` and `Get-Acl` fail. The installer's loader and the app now set the two module folders of Windows PowerShell as their first step.
- **Own values** — one text value per setting in `HKLM\SOFTWARE\GameOptimizerPro`, written before the change; the first one wins, and if it can't be written the tweak stops without changing anything. Power values are noted per plan; a plan that already holds the tweak's value is not noted, because it may come from 1.3.3 or older. `PnPCapabilities` is only removed or set back where it still holds the tweak's 24 (drivers from Killer and Atheros bring values of their own).
- **Game Bar links** — `ms-gamebar`, `ms-gamebarservices` and `ms-gamingoverlay` point to `systray.exe`, a Windows program that ends at once; only for the current user, only if the Game Bar is really gone and nothing else handles them. *Revert* deletes only the entries this app made.
- **Backup** — every export is checked, and so are the folder and the two extra files.
- **Store** — with the new database (`store-<id>.db`) Windows deletes or ignores the old `store.db`. *Revert all* takes the lock off every `store*.db`, only if this app had applied the tweak.
- **Tests** — 20 new scenarios on both test PCs (own page file, power plan, power values, adapters, links, refused notes, values of 1.3.3); new unit tests run the real *Apply* handler, a refused backup and the start out of PowerShell 7 with its original module files. The real system unchanged.

</details>

---

## [1.3.3] — 2026-12-10

Checked after the December 2026 Windows update (KB5135566, build 26300.10248). No new tweaks, nothing removed: 105 tweaks, presets 17 / 66 / 82.

- **Clearer note on *Disable Windows Search Indexing*** — since the November 2026 update ([KB5132057](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132057-windows-11-25h2-26h2-update)), a File Explorer search from *This PC* also goes through the search index. The description now says that without the index, file search in File Explorer is much slower, and that indexing is better left on if you search for files there often.

<details>
<summary><b>Development log — 1.3.3</b></summary>

- **Checked after [KB5135566](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135566-windows-11-24h2-25h2-26h2-security-update)** (December 8, build 26300.10248) on the dev PC, read only: the update reset none of the applied tweaks, and its release notes touch no registry value, policy, service or task the app uses. The new Windows Search is rolling out gradually, English first — whether it honours *Disable Bing in Windows Search* can't be checked on this PC yet.
- **Tests** — unit tests, both test PCs and the offscreen app test pass on the new build; the real system unchanged.

</details>

---

## [1.3.2] — 2026-12-03

Fixes from a second complete read of the code. No new tweaks, nothing removed: 105 tweaks, presets 17 / 66 / 82.

- **DNS: Revert brings back the right servers** — if you changed the DNS servers by hand after an *Apply* and then applied a DNS tweak again, *Revert* went back to the older setting. And if you applied it on Wi-Fi and reverted while the network cable was in, the Wi-Fi adapter kept the DNS provider. Both fixed. If Windows refuses the change, the app now says so and remembers your old servers for the next try.
- **Laptops: your own battery settings stay** — reverting a power tweak also reset the value for battery operation, which these tweaks haven't touched since 1.2.8. Now it is only reset where 1.2.7 or older had changed it.
- **BIOS Guide** — recognizes the Ryzen 9 9950X3D2. With "Info: DE" the notes on what was detected, the status texts and the hints are German too.
- **Video memory with older graphics drivers** — drivers that store the amount as binary data were ignored, so the app could show a wrong amount.
- **Startup Manager** — an entry with square brackets or a star in its name shows the right status.
- **Services Manager** — says how many services could not be changed instead of only "done".
- **Info: DE / EN** — switches the remaining tooltips as well; "no reboot needed" next to *Revert all* was wrong for some tweaks and now says that some changes only show after a restart.
- **Small things** — Startup and Services Manager can't be opened while tweaks are being applied; the live monitor counts Mbps in millions, like your provider does.

<details>
<summary><b>Development log — 1.3.2</b></summary>

- **DNS** — the servers are recorded and saved before anything is changed. An existing record is replaced when the adapter now holds servers that are not from one of the providers. The revert goes by the recorded adapters, connected or not; a failed adapter keeps its record.
- **Battery values** — read with `powercfg /QH`; only the exact values that 1.2.7 and older wrote are reset to the plan's default.
- **Video memory** — a byte array that passes through a PowerShell function arrives as a plain object array, so the old type check never matched.
- **Tests** — new scenarios: DNS changed by hand between two *Apply*, applied on Wi-Fi and reverted on the cable, a refused DNS change; own and left-over battery values; video memory as binary data; a startup entry with brackets in its name; the new processors; German notes in the BIOS Guide. Both test PCs, the unit tests and the offscreen app test pass; the real system unchanged.

</details>

---

## [1.3.1] — 2026-12-03

A clean-up release after a fourth audit: GameOptimizerPro sticks to Windows itself. 105 tweaks, presets 17 / 66 / 82.

- **No more "tweaks were reset" message every few days** — *Disable Scheduled Telemetry Tasks* also switched off two Windows tasks that send nothing (*PcaPatchDbTask* updates the compatibility database, *StartupAppTask* shows a notice about too many startup entries). Windows kept switching the first one back on, and the app reported that at the next start. Both are left alone now; *Revert* still switches them back on.
- **GPU tweaks removed** — *Enable MSI Mode*, *Increase GPU Timeout Tolerance (TDR)*, *AMD: Disable ULPS* and the "GPU Priority" value of the MMCSS gaming profile are gone, and with them the GPU tab. Current drivers already use MSI, Microsoft documents the TDR values for testing only and "GPU Priority" as not used yet, and ULPS never showed a gain with a single card. Already applied? *Revert all* removes the TDR values and switches ULPS back on if this app switched it off. *Enable Hardware-Accelerated GPU Scheduling (HAGS)*, a Windows setting, and *Clear Shader Cache* stay.
- **If you ever reverted *Enable MSI Mode*** — up to 1.3 its revert deleted a value that the graphics driver itself had set, which can put the card on older line-based interrupts. Installing the graphics driver again puts it back. Nothing to do if you only applied it, or never touched it.
- **Cleanups say what they delete for good** — the question before *Apply* now lists every ticked cleanup by name under "Can't be undone", with an extra warning that *Empty Recycle Bin* empties the bin on all drives.
- **Run Disk Cleanup is safe now** — it used Windows' "very low disk space" mode, which deletes whatever Windows or the last manual run had ticked: that can include the Recycle Bin and, on some Windows versions, the Downloads folder. It now cleans a fixed list (temporary files, caches, update leftovers, crash and log files) and leaves the Recycle Bin, Downloads, the previous Windows version and drivers alone. Installed updates can still be uninstalled afterwards.
- **Clear Shader Cache finds the caches** — current NVIDIA drivers keep most of theirs in *LocalLow*, AMD drivers in folders of their own; both were missed. The settings of the AMD software stay.
- **Dynamic Tick status** — shows "unknown" instead of "inactive" when Windows refuses to read the boot settings.

<details>
<summary><b>Development log — 1.3.1</b></summary>

- **Audit** — every action, revert and status check read again line by line, every claim compared with Microsoft's documentation, the app's record on a real PC compared with what Windows had really changed back (read only).
- **PcaPatchDbTask** — its run times on a PC where the tweak was active show that it was switched on again; `PcaSvc.dll` (the Program Compatibility Assistant service) names the task.
- **MSI revert** — the INF of the current NVIDIA driver writes `MSISupported = 1` itself, so a missing value is not the driver's default. For the same reason *Revert all* does not touch the value.
- **ULPS** — other tools set the same value, so *Revert all* only switches it back on where the app's own record says that this app switched it off. The record keeps that entry although the tweak is gone.
- **Disk Cleanup** — Microsoft's documented way for a fixed selection (`StateFlagsNNNN` + `cleanmgr /sagerun:NNNN`); the ticks are removed again right after. DISM runs without `/ResetBase`.
- **Tests** — new scenarios: no tweak writes to the graphics driver or card, ULPS / TDR / MSI left by older versions, the two compatibility tasks, the categories Disk Cleanup really gets, driver shader caches, unreadable boot settings, the text of the cleanup warning. One new script runs all tests and compares versions, hashes, counts in both READMEs and the presets in one go. Both test PCs, the unit tests and the offscreen app test pass; the real system unchanged.

</details>

---

## [1.3] — 2026-11-27

- **Explanations in German everywhere** — "Info: DE" now also switches the explanations on every page, not only the tweak descriptions and the BIOS Guide: the dashboard (optimization score, monitor, memory integrity / VBS / drive encryption, live monitor, ping test, snapshot, safety net), the Presets page, Backups & Log, the notices on the tweak tabs, the status tooltips of the tweaks, and the descriptions and messages in the Services and Startup Manager. Names, buttons and labels stay English.
- **What memory integrity and VBS are** — the dashboard now says what the two security features do (in both languages), not only whether they are on.

<details>
<summary><b>Development log — 1.3</b></summary>

- **How** — every explanation text keeps its English and German version and switches with the button; texts that are built anew (score, safety net, snapshot results, ping results) are written in the current language. The version is 1.3 because the user named this step so (1.3 – 1.5 of October were renumbered to 1.2.1 – 1.2.3 back then; the tags are free).
- **Tests** — the offscreen app test (started like the installer) switches to German, takes screenshots of the dashboard, presets and backups pages, checks that all registered explanation texts are German, and that they are English again after switching back. Both test PCs, the unit tests and the app test pass; the real system unchanged.

</details>

---

## [1.2.12] — 2026-11-27

*1.2.11 was published by mistake on the 1.2.10 commit (its tag can't be moved) — 1.2.12 is the release with these changes.*

- **Started through the installer, several parts of the window didn't work** — since 1.2.6 the installer starts the app in a way in which some button and timer handlers could not find the app's own functions: the sidebar buttons, the live monitor (it stayed at "--"), the notice about a newer version and *Compare* under Snapshot. Since 1.2.8 that showed up as "Set-Bar / Show-UpdateNotice is not recognized" messages. They work again however the app is started.
- **Bigger window at the start** — it opens as large as the dashboard needs (up to 1400 × 1040), so nothing has to be scrolled on a 1080p or 1440p screen; smaller screens get the most the screen allows.
- **Safety net card** — a long value (e.g. the drift record of an older version) no longer runs over its label; it wraps.

<details>
<summary><b>Development log — 1.2.12</b></summary>

- **Cause** — handlers made with `.GetNewClosure()` look functions up in PowerShell's global scope only. Started with `-File` (the app's own restart paths, and the tests) the script runs there; started with `& file` (the installer since 1.2.6) or as `.\GameOptimizerPro.ps1` from a PowerShell window it runs in a scope of its own. The app now also publishes its functions globally before the first handler can run.
- **Tests** — the offscreen app test now starts the app like the installer, clicks a real sidebar button, waits for the live monitor to show values, records every error the dispatcher catches (must be 0) and can never show a popup on the screen. Both test PCs, the unit tests and the app test pass; the real system unchanged.

</details>

---

## [1.2.10] — 2026-11-27

A third audit, run the same way as the one before 1.2.8 — and started over after every round of fixes until it found nothing more.

- **"CPU Priority for Games" did the opposite** — it wrote 26 as a decimal number instead of 0x26. Windows reads decimal 26 as long, fixed time slices with no priority for the program in the foreground — close to the "Background services" setting. It now sets "Programs" (0x26: short, variable time slices, the game in the foreground gets three times as long a turn), which is also the Windows default on Home and Pro. Where GameOptimizerPro recorded the tweak, the next start offers the fix ("no longer in effect") and says why; otherwise tick it and apply it again.
- **Two tweaks left the presets** — *Disable Fullscreen Optimizations* (Minimal) and *Disable Prefetch & Superfetch* (Balanced): Microsoft measured fullscreen optimizations as fast as exclusive fullscreen for almost all players, and documents Prefetch / SysMain as making Windows and apps start faster, from SSDs too. Both stay available by hand, with honest descriptions. Presets: 17 / 68 / 84 tweaks.
- **Honest descriptions** — Nagle (only TCP; most online shooters use UDP), MMCSS gaming profile (only for games that register as game threads), MSI mode (current drivers mostly use it already), AMD ULPS (no proven gain with a single card), memory compression (only works when RAM runs low), display sleep (the battery value was never set on laptops). The Services Manager no longer calls SysMain "unnecessary on SSDs"; the Presets page no longer mentions HPET and calls Aggressive "Balanced +" instead of "Everything".
- **Cleanups in shared folders** — before cleaning `Windows\Temp` or the error-report queues the app switches on Windows' *RedirectionGuard*: junctions a standard user made are not followed at all any more, so the moment between listing and deleting can't be used to redirect a delete either. *Clean System Logs & Crash Dumps* leaves the installer's folder alone (like *Clean Temp Files*), and big cleanups keep the window answering.
- **The window waits for a running Apply / Revert** — since 1.2.8 the window keeps answering during long steps, and closing it then let the work go on without a window. Now it can be closed once the step is done.
- **Startup Manager** — entries whose name starts with "PS" (e.g. *PS Remote Play*) were hidden; they are listed now.
- **Installer** — removes only its own old folders in `Windows\Temp` (owned by the administrators, no links).

<details>
<summary><b>Development log — 1.2.10</b></summary>

- **Rounds** — round 1: the code read again flow by flow (Apply, Revert, drift check, cleanups, installer, Services and Startup Manager) and every claim in the preset and tweak texts checked against Microsoft's documentation; round 2 found a missing-variable edge in the new cleanup code, round 3 the SysMain text in the Services Manager, round 4 the "PS" filter in the Startup Manager, round 5 nothing.
- **Sources** — Microsoft Learn: Win32PrioritySeparation (the AABBCC bit fields), *Demystifying Fullscreen Optimizations* (DirectX blog), Enable-MMAgent (application launch prefetching), the VDI optimization guide (SysMain), TcpAckFrequency, PROCESS_MITIGATION_REDIRECTION_TRUST_POLICY and the MSRC blog on RedirectionGuard.
- **Measured** — on the developer PC, read only: Windows PowerShell 5.1's `Remove-Item -Recurse` removes a junction itself, not what it points to — but a delete through a junction in the *path* hits the target, and that is what RedirectionGuard closes. RedirectionGuard tested in a separate process: a junction a standard user made is blocked, normal folders work.
- **Tests** — new scenarios: processor scheduling (Windows default, the old 26, the drift offer, Apply, a decode table), RedirectionGuard only outside the user profile, the installer's folder kept by the system-log cleanup, preset contents and sizes; new unit tests: RedirectionGuard on real NTFS, startup entries named "PS…". Both test PCs: no failures, presets 17 / 68 / 84 without errors; the offscreen app test passes; the real system unchanged.

</details>

---

## [1.2.9] — 2026-11-26

A second check of the 1.2.8 fixes, the same way the audit ran, found two more places of the junction kind.

- **Clear Shader Cache** empties the NVIDIA, AMD and DirectX shader caches through the same safe cleanup as the other cleanups — never through a junction or symbolic link.
- **Old registry backups** — the pruning of old backup folders leaves out links: a junction with a backup's name is never followed.

<details>
<summary><b>Development log — 1.2.9</b></summary>

- **Second pass** — every place where the app (as administrator) deletes, starts a program or reads a file from the user profile listed and checked again; the two places above were the only ones left with the old delete pattern. Also checked against Microsoft Learn: Windows' *Administrator protection* really runs elevated apps under a hidden, profile-separated account (the 1.2.8 account warning names it).
- **Tests** — new scenario: shader cache with a junction inside (cache gone, the junction's target kept). Both test PCs, the unit tests and the offscreen app test pass; the real system unchanged.

</details>

---

## [1.2.8] — 2026-11-26

A second full audit — the code, the presets and every claim in the descriptions checked again, against Microsoft's documentation where Windows decides. Everything it found is fixed.

- **Safer presets** — *Disable Write-Cache Buffer Flushing* is no longer in *Aggressive*: a power cut or a hard reset after a freeze can lose data and damage the file system, for practically no gain in games. Ticked by hand it asks once more. *Disable Dynamic Tick* and *Increase GPU Timeout Tolerance (TDR)* left *Balanced* — Microsoft documents both as settings for debugging and testing only. *Block Telemetry Hosts* moved from *Balanced* to *Aggressive*: Microsoft Defender reports it as *HostsFileHijack*. Presets: 18 / 70 / 86 tweaks.
- **"Disable HPET" is now "Disable Dynamic Tick (bcdedit)"** — it never switched HPET off (that only works in the BIOS); the new name and text say what it does. Old records and saved lists with the old name still work.
- **Laptops** — on a PC with a battery the power plan tweaks and the Ultimate plan change only the "plugged in" values; sleep, CPU down-clocking and link power saving on battery stay as they are.
- **Revert all and old records** — the record of 1.2.5 and older also listed settings that were already on before (Windows' or your own). Revert all no longer sets those back on its own: it ticks the ones still active, and you choose with *Revert selected*.
- **Nothing lost when the app is closed mid-Apply** — every tweak is recorded the moment it runs (until now only after the last one), and app removals, the Recall removal and the OneDrive uninstall run in the background: no more "Not responding".
- **Windows Home** — *Disable Lock Screen*, *Disable Storage Sense*, *Disable Activity History* and *Disable Widgets* are greyed out there (*Pro and up*): Home ignores those policies, and since 24H2 Windows blocks programs from flipping the Widgets switch. Until now they showed "active" on Home without any effect.
- **Honest descriptions** — telemetry (fully off only exists in Enterprise / Education / Server), Copilot (the policy only affected the old Copilot sidebar — removing the app is what counts), Recall (the snapshot policy works on Enterprise / Education only), TDR, Clean Temp Files.
- **Clean Temp Files** no longer empties Prefetch (that slowed the next starts down — *Clean Prefetch Data* does it on purpose), and no cleanup goes through a junction or symbolic link any more: as administrator, a link someone puts into `Windows\Temp` could otherwise have led it to files elsewhere.
- **32-bit PowerShell** — started from "Windows PowerShell (x86)", the app reopens itself in the 64-bit one; in the 32-bit one several tweaks wrote to the wrong part of the registry while showing as active.
- **Another account's admin rights** — started with an administrator password typed in on another account (or with Windows' *Administrator protection*), the app says so: the per-user tweaks would change that account's settings, not yours.
- **Smaller fixes** — a restore point Windows refused with a warning no longer counts as created; *Revert selected* keeps what it couldn't set back in the record; the DNS revert leaves VPN and virtual adapters it never changed alone; the DNS servers from before a DNS tweak are kept where only administrators can write (until now a file in your profile); the app's own registry notes are in the registry backup; old backups from 1.2.5 and before are pruned with the others (20 are kept); the app list at startup is read once, not twice; an unexpected error in a button no longer closes the app.
- **Installer** — starts the app without `-WindowStyle Hidden -ExecutionPolicy Bypass` on the command line (the pattern antivirus heuristics flag); the bug report form reminds you that the log shows your Windows user name.

<details>
<summary><b>Development log — 1.2.8</b></summary>

- **Sources** — Microsoft Learn: BCDEdit /set (useplatformtick, disabledynamictick: debugging only), TDR registry keys (testing and debugging only), BitLocker and BCD settings (both bcdedit values are on the ignored list — no recovery prompt), Policy CSP edition tables (ADMX_ControlPanelDisplay, Storage, NewsAndInterests, Privacy, System, WindowsAI), WOW64 shared and redirected registry keys, Checkpoint-Computer (one point per 24 h, reported as a warning).
- **Junction test on real NTFS** — a junction to a folder with files, inside the folder being cleaned and one level deeper: the files behind it stay, the links stay, everything else goes. Windows PowerShell 5.1's `Remove-Item -Recurse` was not trusted with this any more.
- **Tests** — the test PCs now model junctions, batteries and wildcards that match one folder level (like the real file system); new scenarios: battery (AC only), junctions in `%TEMP%` and `Windows\Temp`, Prefetch left alone, the DNS record moved from the old file (broken lines dropped), the hosts tweak not offered again after Defender, preset contents, the four Home-gated policies. New unit tests: the junction cleanup on real NTFS, the background runspace, battery detection, the 32-bit relaunch path, the Explorer owner check (found a wrong `InvokeMethod` call before release). Both test PCs: no failures, the real system unchanged.

</details>

---

## [1.2.7] — 2026-11-20

A faster and sturdier start: the window is there in about 2 seconds instead of 6 to 7, with the same checks and the same results, and a Windows component that hangs no longer keeps the splash on screen.

- **Starts about three times faster** — from the first line of the script to the open window 2.2 s instead of 6.5 s (dev PC, measured offscreen); the status checks of all 108 tweaks take 0.5 s instead of 3.5 s.
- **Registry values read directly** — the status checks read a few hundred registry values at every start through Get-ItemProperty, which raises (and swallows) an error for every value that isn't set: 1.5–3.5 ms each. They are read through .NET now — about 20× faster, with exactly the same values (also 0xFFFFFFFF, binary and multi-string values, `*` names).
- **Network checks without three modules** — LSO, both DNS checks and TCP auto-tuning read the WMI classes that Get-NetAdapter, Get-DnsClientServerAddress and Get-NetTCPSetting show, without loading their modules (together ~1.4 s at every start).
- **Slow reads on a background thread** — the app list of every account (seconds on some PCs, and read three times per round of checks until now), memory compression, reserved storage and the NVMe drives are read while the window is built; the five checks that need them run last. Values several checks share (connected adapters, app list) are read once per round.
- **No endless splash** — the WMI queries at startup and in the status checks have a time limit (10 s, 2 s once one has hung): a value that can't be read shows "unknown" and the window opens. A part of the dashboard that fails goes to the log, and the app opens on the tweak list.
- **One copy at a time** — a second start (a second click while the first one is still loading) says the app is already running, instead of applying and reverting next to it.
- **PowerShell 7** — started from pwsh, the script opens itself in Windows PowerShell 5.1, which it needs.
- **"Unknown" instead of a wrong answer** — *Remove Copilot* showed "active" when the app list couldn't be read, *Disable TCP Auto-Tuning* "not active" when its setting couldn't be read (a false "switched back" notice at the next start). Both say "unknown" now.
- **BIOS guide built when it is opened** — 0.2 s less at every start for a page many never open.

<details>
<summary><b>Development log — 1.2.7</b></summary>

- **Measured first** — a profiling copy of the app (offscreen, read only) timed every startup phase and every status check: loading the NetAdapter (0.66 s), NetTCPIP (0.44 s) and DnsClient (0.25 s) modules and the Get-ItemProperty errors were most of the 3.5 s of checks; building the rows took 0.5 s. PowerShell itself needs ~0.55 s to start, parsing the script 0.08 s.
- **Same results** — Get-RegVal compared with Get-ItemProperty on 29 real values (DWORD above 0x7FFFFFFF, QWORD, binary, multi-string, expandable string, `(default)`, `*` names, PSPath forms, missing keys): identical; 200 missing values in 14 ms instead of 311 ms. The WMI network reads compared with the cmdlets on the dev PC: the same adapters, DNS servers (IPv4 + IPv6), TCP and LSO values.
- **Rows** — one event handler for all rows instead of a new script block per row (~0.3 ms each), `::new()` instead of New-Object, the colour mixes cached; first all rows, then the status of all of them in one round.
- **Tests** — new unit tests: single instance, PowerShell 7 restart, the shared reads of a round (errors kept too), the background reads taken over, a hanging background read given up after the wait, the WMI time limit and its 2 s breaker. The test PCs model the new reads; a gate stops tweak code that reads the registry or WMI directly past the mocks. The test copies write their logs into the test folder, not into `%TEMP%`.
- **Checked after KB5132057** (November 19 preview, build 26300.10075) on the dev PC, read only: all 108 status checks give the same results as before the update, the services and scheduled tasks the tweaks switch are still there, and the release notes change no registry value, policy, service or task the app uses. To watch: the new Windows Search (gradual rollout, English first) and File Explorer's index-based *This PC* search — *Disable Windows Search Indexing* turns the index off.

</details>

---

## [1.2.6] — 2026-11-14

A full audit of 1.2.5 — every tweak, revert, status check and button read again, and the new parts checked against the PC itself (read only). Everything it found is fixed; tweaks without a documented effect are gone (114 → 108).

- **Revert all only sets back what the app applied** — until now it set every tweak to the Windows default, applied or not: light mode, location on, hibernation on, folder views deleted, the timeouts of every power plan rewritten. It now works from the list of what GameOptimizerPro applied; settings you made yourself stay.
- **Reverts write the real Windows defaults** — the power reverts put back each plan's own default (until now PCIe link state went to *maximum power savings*, disk sleep to 30 min, the CPU minimum to 5 % even on *High performance*); the TCP revert switched ECN and timestamps **on**; the Svchost revert wrote 380000 instead of 0x380000 (≈ 370 MB instead of 3.5 GB) and its status was green on every untouched Windows; the HAGS revert switched HAGS **off** — it now puts back what was set before.
- **Restore point that can't be made is no longer hidden** — the dashboard showed "on" no matter what. With System Protection off, the app now asks before removing apps: turn it on and make the point, go on without, or stop. A failed restore point stops too, unless you say otherwise.
- **Apply leaves active tweaks alone** — running them again deleted every folder view and restarted Explorer each time, and after *Verify* (which ticks everything active) it asked for a restore point for apps that were long gone.
- **SystemResponsiveness 10 instead of 0** — Microsoft: values below 10 are treated as 20, the Windows default. *Set Audio Service High Priority* and *Disable Network Throttling Index* wrote 0, so that part did nothing.
- **DNS status checks IPv6 too** — an adapter whose IPv6 DNS still came from the router showed Cloudflare / Google as active. The DNS tweaks now only change the physical adapters (VPN, Hyper-V and WSL keep theirs), and an own list like "1.1.1.1 + Pi-hole" is remembered for the revert.
- **Removed: 6 tweaks without a documented effect** — *Optimize TCP Settings* (sets Windows defaults), *Disable QoS Packet Scheduler Limit* (the 20 % only apply to programs that reserve bandwidth), *Optimize NVMe Queue Depth*, *Enable Start Menu Previous Layout* (no longer works on current builds), *AMD: Shader Cache* and *AMD: Anti-Lag*. *Revert all* removes what they wrote.
- **Honest names and presets** — *Disable Windows Update during Gaming* is now *Disable Automatic Windows Updates* (it always switched them off for good) and in no preset; *Disable Background App Throttling* is now *Stop Background Apps (All Editions)* (the undocumented kernel value is gone); *Disable TCP Auto-Tuning* (caps downloads at the 64 KB window) and *Disable Scheduled Defragmentation* (on SSDs it only stops the weekly retrim) left the presets.
- **Remove Other Bloatware only removes what Windows put there** — Spotify, Netflix, Instagram & co., the Media Player and *Get Help* are no longer on the list; the confirmation shows what goes on your PC. *Remove Xbox Apps* now really removes Xbox TCUI (the old pattern never matched it); removals cover every account.
- **Smaller fixes** — the Startup Manager shows Store app autostarts, the boot delay Windows logged (it read a wrong event and never showed anything) and counts only real successes; Services marks the Insider service and the touch keyboard service as risky and mentions Game Pass for the Xbox services; long descriptions open with *Show more*; the restart question only comes when a tweak needs it; the score is measured against the Balanced preset; *Disable Hibernation* says that Fast Startup goes off too; three more telemetry tasks (WinUtil parity); real umlauts in the German texts.
- **Backups are ~3 MB instead of ~38 MB** — only the parts of `HKLM\...\Control` the tweaks touch, two single values in `_values.reg`. Only this app's backups are pruned (GameOptimizerPro v2 writes to the same folder).
- **Update notice and installer** — the dashboard says when a newer release is out (one look at GitHub at start, nothing sent). The installer starts exactly the bytes it checked, from a folder only administrators can write to.

<details>
<summary><b>Development log — 1.2.6</b></summary>

- **Checked on the real PC (read only)** — power defaults per plan from `DefaultPowerSchemeValues` (Balanced PCIe 1/2, High performance 0/0, disk 1200 s); the Ultimate plan keeps the template's name resource `powrprof.dll,-19` in every language; System Protection off (`SPP\Clients` empty); a backup into a test folder: 2.6 MB, 65 files, retention 20 with foreign folders untouched; the boot-performance event template (event 101: Name, Path, TotalTime, DegradationTime — the log itself needs admin).
- **Sources** — SystemResponsiveness clamping: Microsoft's MMCSS documentation. QoS: Microsoft's QoS Packet Scheduler documentation ("if no QoS-aware application reserves any bandwidth, this setting has no effect"). Start menu override: WinUtil's own note that it no longer works on newer builds. Svchost default 0x380000. Telemetry tasks: WinUtil's *Disable Telemetry*.
- **Installer** — the elevated PowerShell reads the file once, hashes those bytes and writes them into a new folder under `Windows\Temp` with only SYSTEM and Administrators on its ACL; tested with a matching and a swapped file.
- **Old baselines** — files from 1.2.5 list every tweak that was active; renamed tweaks map to their new names, removed ones drop out, and the first drift notice after the update says that a newer version may check more settings.
- **Tests** — the test PCs now have the real Windows defaults (Svchost, power plans per plan), IPv6 DNS, a machine-wide OneDrive and the Xbox / bloatware packages that must stay; new scenarios for every fix; *Revert all* in the preset test works like the app (applied list only); static checks 0 findings; the real window offscreen incl. *Show more*; the real system unchanged.

</details>

---

## [1.2.5] — 2026-11-12

Two more audits, checked against the code — what holds is fixed, plus a few things that make the tool nicer to live with.

- **The installer never runs a file with the wrong checksum** — before, typing "YES" started it anyway. Right after a release GitHub keeps serving the previous script from `main` for up to 5 minutes, so the installer now downloads the copy of its own release tag (which never changes) and uses `main` only as a fallback; a mismatch stops with a clear message.
- **DNS revert brings back what you had** — *Set DNS to Cloudflare / Google* remember the adapter's own DNS servers (a Pi-hole, a company DNS) and the revert writes exactly those back, or switches to automatic if that was the setting. An adapter where you added a server of your own next to Cloudflare / Google is left alone.
- **Registry backups can remove what was new** — each backup now also has `_remove-new-keys.reg` for keys that didn't exist yet; the Backups page says honestly what a double-click restores. Only the newest 20 backups are kept (each one is around 40 MB), and only the newest 20 logs.
- **Revert selected** — sets only the ticked tweaks back to the Windows default, not everything.
- **Your own selection** — save the ticked tweaks to a text file on the Presets page and tick them again later or on another PC.
- **Disk Cleanup doesn't freeze the window** — cleanmgr and DISM (often 5–15 minutes) run in the background, the status bar counts the seconds.
- **Dashboard** — also shows virtualization-based security (VBS), which can keep running with memory integrity off.
- **Smaller fixes** — *Revert all* no longer restarts Explorer for a classic right-click menu that was never set; Startup Manager and Services update their rows right after Enable / Disable; both windows open over the app instead of behind it; the drift check at start no longer runs every check twice; the status of *Disable Input & Speech Data Collection* also covers the feedback policy on Pro.

<details>
<summary><b>Development log — 1.2.5</b></summary>

- **Audit 1 (1.2.4)** — all three points confirmed: installer override, DNS revert on mixed lists, backups without the missing keys.
- **Audit 2** — written for the old 1.3; its bugs were fixed in 1.2.2 except the Explorer restart. Of its nine extra points one was outdated (the test harness already allows `Out-String`) and one didn't apply (the tests folder isn't published, no user name is in the repo); the rest is in.
- **Suggestions not built** — AMD ReBAR detection through `KMD_RebarControlMode`: that value is a driver preset that is 1 after every install, whatever the BIOS says. Measuring the BAR size through WMI doesn't work either: on the RTX 4080 it reports 16 / 32 MB windows while `nvidia-smi` shows the 16 GB BAR.
- **Tested on the real PC (read only)** — the new backup with its missing-keys file and the cleanup to 20 folders, run against the live registry into a test folder.
- **Found while releasing** — a query string does not get past GitHub's cache of `main` (same ETag, cache hit), so a "download again past the cache" retry would not help; the tag URL is fresh at once. Tested: with the tag the new script verifies; without one the fallback gets the cached old script and the installer stops.
- **Tests** — new scenarios for the DNS restore (Pi-hole, switching providers, a mixed list, automatic), the Explorer restart and Disk Cleanup; static checks now 0 findings; the real window offscreen with the new buttons; the real system unchanged.

</details>

---

## [1.2.4] — 2026-11-12

Three fixes and twelve new tweaks from a comparison with Winhance — each one checked against the code, the fresh Windows 11 26H2 PC and Microsoft's documentation (including which editions read a policy).

- **Disable Audio Enhancements works again** — Windows 11 refuses direct writes to the audio endpoint store (tested on 26H2 with a test value), so the old tweak changed nothing. It now goes through the Windows audio interface like the Sound control panel, reads every value back, counts only real successes and reports a refusal as an error. Only devices that are there (active or unplugged) count, not the ones Windows only remembers.
- **Remove Xbox Apps** — the description warns that the Xbox sign-in for Game Pass and Store games, Xbox mode and Game Bar recordings are gone until the apps come back from the Store; it moved from *Balanced* to *Aggressive*.
- **Optimize Visual Effects** — also switches off the single effects (shadows, window contents while dragging, the translucent selection rectangle, icon shadows) like *Adjust for best performance*; ClearType stays on. Full effect after signing out and in.
- **12 new tweaks** — *Disable Tips, Ads & Suggestions*, *Stop OneDrive Folder Backup*, *Disable Input & Speech Data Collection*, *Disable Remote Assistance*, *Disable Startup App Delay*, *Block Background Apps (Policy)*, *Exclude Drivers from Windows Update*, *Hold Feature Updates (Stay on Current Version)*, *Alt+Tab Without Browser Tabs*, *Disable Dynamic Lighting*, *Disable USB 3 Link Power Management* and *Disable Wake Timers*. Now **114 tweaks**.
- **More in existing tweaks** — telemetry tasks: feedback prompts, the error-report upload queue and the power-efficiency analysis; Bing search: search highlights and cloud content search; Recommended in Start: recent files and recommendations off on every edition; Xbox Game Bar: the controller's Xbox button.
- **Greyed out by edition** — policies Windows Home doesn't read are marked *Pro and up*; *Disable Consumer Features* is *Enterprise only* now, as Microsoft documents it.
- **Dashboard** — shows memory integrity and the encryption of drive C: (both cost performance), read only.

<details>
<summary><b>Development log — 1.2.4</b></summary>

- **Checked on the real PC (read only)** — every target: scheduled tasks (*PI\Sqm-Tasks* is gone on 26H2 and is skipped), power settings (USB 3 link power management is hidden in Power Options and only shows with `powercfg /qh`), registry values and permissions, the audio devices through the audio API (three devices; one active device still had its enhancements on).
- **Microsoft docs, edition column** — *ExcludeWUDriversInQualityUpdate*, *TargetReleaseVersion* / *ProductVersion*, *LetAppsRunInBackground* and *DoNotShowFeedbackNotifications* are read from Pro up; *AllowWindowsConsumerFeatures* only on Enterprise / Education; *HideRecommendedSection* lists Pro.
- **Not built, with reasons** — *NoAutoRebootWithLoggedOnUsers* (a legacy policy Microsoft lists as not applicable to Windows 11, and the Windows Update tweak already switches automatic installs off); Wi-Fi power saving on AC (Windows already ships *Maximum performance* there); voice activation for apps (the setting doesn't exist on 26H2); *ContentDeliveryAllowed* / *SubscribedContentEnabled* (not documented whether they also turn off the Spotlight pictures); the software installer and the app-removal list are left for a round of their own.
- **Status checks count deviations** — a value that is missing or changed back is never "done" (the 0-is-falsy trap).
- **Tests** — the test PCs now model the audio API (incl. a device that refuses), hidden power settings, binary registry values and Windows Home; new scenarios for every fix and new tweak; static checks, unit tests and the real window offscreen; the real system unchanged.

</details>

---

## [1.2.3] — 2026-10-29

Checked on a fresh Windows 11 26H2 (build 26300): tweaks that no longer do anything are gone, and four status checks read the right thing again.

- **3 tweaks removed** — *Remove Cortana* (Windows 11 24H2 and later ship without Cortana), *Remove Microsoft Teams (Personal)* (no longer preinstalled, and Windows locks the auto-install value so even an administrator can't write it) and *Remove Chat Icon from Taskbar* (the Chat button became a normal Teams app with 23H2). Now **102 tweaks**; *Revert all* also removes what the old ones left behind.
- **Disable Scheduled Telemetry Tasks** — 24H2 and later run the appraiser as *Microsoft Compatibility Appraiser Exp* and dropped *ProgramDataUpdater*; the tweak now switches the new task off too, and the status checks every task this Windows has instead of one that no longer exists.
- **Disable Widgets** — Windows blocks writing the taskbar value, so the status now reads the policy that turns Widgets off. Before, it stayed red although Widgets were off.
- **Disable Audio Enhancements** — playback devices Windows only remembers (an old monitor, a removed headset) are skipped; they kept the status red.
- **Optimize TCP Settings** — a `netsh` option Windows 10 and 11 no longer know (*chimney*) is gone.

<details>
<summary><b>Development log — 1.2.3</b></summary>

- **Real-system check** — every status check run read-only on the fresh 26H2 PC, plus the targets themselves: services, scheduled tasks, apps, network adapter settings, playback devices and registry permissions.
- **Found** — the telemetry check asked for a task that doesn't exist on 24H2+; the Communications key belongs to TrustedInstaller (administrators may only read it); TaskbarDa is refused (User Choice Protection Driver), the Widgets policy is written; twelve remembered audio devices without the value (all "not present"); `netsh … chimney` answers "not a valid argument".
- **Not changed** — *Disable Energy-Efficient Ethernet* is correct: the Realtek driver turns EEE off by default, Green Ethernet is still on until the tweak runs.
- **Tests** — the NVIDIA test PC now models 26H2 (new task layout, refused registry writes); new scenarios for the telemetry tasks, Widgets, audio devices and the retired values; unit tests, static checks, the real window offscreen; the real system unchanged.

</details>

---

## [1.2.2] — 2026-10-22

Two more external reviews, checked against the code — what holds is fixed.

- **"All" ticks only what you see and can use** — the open tab (or the search hits), never greyed-out tweaks (Windows 11 only, AMD only, Enterprise only). *Apply* never runs a greyed-out tweak, and the two DNS tweaks are never ticked together.
- **Apply says what didn't take** — failed tweaks and tweaks Windows still reports as not in effect (a policy, antivirus or a driver without that option) are listed in the result and the log, instead of "applied successfully". The HPET tweak notices when bcdedit is refused (Secure Boot / BitLocker policy).
- **Revert all leaves your own DNS alone** — only adapters that use Cloudflare / Google go back to automatic; a Pi-hole, router or company DNS stays. Windows 11 reverts no longer run on Windows 10, and *Disable Bing* reverts to "not set" instead of writing 1.
- **Remove Other Bloatware** — the status checks the whole list it removes (Windows 11 ships no Candy Crush, so an untouched PC used to show green).
- **Disable Location Tracking** also stops the running service, and the status check covers it.
- **Get Started & Copilot sign-in screens** — greyed out on Home / Pro (*Enterprise only*), so presets skip it there.
- **Remove Windows Recall** counts as a removal: a restore point first, the *removes app* badge. The confirm dialog names every removal.
- The log retries a locked file before dropping a line; registry backup files can't overwrite each other.

<details>
<summary><b>Development log — 1.2.2</b></summary>

- **Two reviews** — the first with nine general points, the second fact-checked it and added eight findings. Confirmed and fixed: exit codes of external tools not checked, "All" ticking greyed-out tweaks, the DNS revert, Windows 11 reverts on Windows 10, the Bing revert, the bloatware check, the location service, Get Started selectable on Home / Pro, Recall without a restore point, leftover NVIDIA code.
- **Not changed, with reasons** — powercfg output is read by its hex values, not its labels (labels are translated, label parsing would break on every non-English Windows), and `/SETACTIVE SCHEME_CURRENT` is what makes a change take effect without a restart; `Get-WmiObject` works in Windows PowerShell 5.1, which the tool is built for; the retired-value cleanup is meant to remove exactly what older versions wrote; the installer already stops with an error message when the launch fails; *Revert all* sets personal settings such as dark mode back to the Windows default by design — its dialog now says so.
- **Found while testing** — a merged line in the test harness had switched off restoring the environment variables after a synthetic run.
- **Tests** — six new scenarios (Pi-hole DNS kept, bcdedit refused, bloatware on Windows 11, location service, Bing revert) and "All" in the real window; the real system unchanged.

</details>

---

## [1.2.1] — 2026-10-22

An honesty pass: tweaks that never did anything are gone, the safety net is lighter, and two dashboard tools work properly again.

- **8 tweaks removed** — the five NVIDIA registry tweaks (low latency / "Reflex", threaded optimization, pre-rendered frames, shader cache size, power management: the driver keeps these in its own profile database and never reads those values), *Disable Spatial Sound* (a value Windows doesn't use), *Disable Audio Device Power Save* (undocumented values; *Disable USB Selective Suspend* covers USB) and *Disable Windows Settings Backup* (an organisation-only policy whose 0 equals the default). Now **105 tweaks**; *Revert all* also removes what the old ones left behind.
- **Get Started & Copilot sign-in screens** — Enterprise / Education only, as Microsoft documents it; on Home / Pro the tweak changes nothing and its status stays grey.
- **Restore point only before app removals** — the registry backup still runs before every Apply and Revert. The 24-hour limit Windows puts on restore points is lifted for that one call only (older versions left it off for good).
- **Services manager** — *Enable* brings back the start type a service had before (*Automatic*, *Automatic (delayed)*), not always *Manual*.
- **Snapshot & compare** is kept after a restart, e.g. across a Windows update. Its result text shows again, and a BIOS Guide filter chip keeps its state.
- **README** — "every setting can be undone": app removals and the cleanups are one-way, and it now says so.

<details>
<summary><b>Development log — 1.2.1</b> (one or two lines per step)</summary>

- **External review** — nine points checked against the code and Microsoft's policy documentation; all confirmed, one with a different cause (the restore-point limit was not in the way — the old code lifted it and never put it back).
- **Tweaks out** — eight removed from every table, the presets (19 / 76 / 91) and the README; *Revert all* removes their values. Only `EnableWindowsBackup = 0` and a frequency of 0 are treated as ours — an organisation's own values stay.
- **Edition check** — `Test-EnterpriseEdition`; the two synthetic test machines now run Pro and Enterprise.
- **Restore point** — only when the selection removes apps; the frequency value goes back to what it was before.
- **Services and snapshot** — original start types and the snapshot are stored in `%LOCALAPPDATA%\GameOptimizerPro`.
- **Found by the app test** — the snapshot / compare buttons and a BIOS filter chip read `$Script:` values inside a closure, where they are empty; they now use the values the closure captured.
- **Tests** — unit tests, static checks, two synthetic PCs (Apply → Check → Revert for every tweak, all presets, 45 scenarios) and the real window offscreen; the real system stays unchanged.

</details>

---

## [1.2] — 2026-10-18

- **Grey dots counted separately** — one-time actions and tweaks that don't apply to this PC (*n/a*) in the counters, the score card and the legend.
- **Telemetry check** needs the DiagTrack service off **and** the policy, so a Windows update that turns the service back on shows up as drift.
- **Network checks** look at every connected physical adapter, not at a Hyper-V / WSL / VPN adapter that happens to come first; NVMe queue depth checks every NVMe drive; Click to Do checks the per-user value too.
- Audio power save touches only device entries; a locked log file can't interrupt a tweak; a direct start without administrator rights restarts itself elevated.

## [1.1] — 2026-10-17

- **New** — *Disable Energy-Efficient Ethernet* (Balanced) and *Disable Interrupt Moderation* (Aggressive): only settings the network driver itself offers, reverted to the driver's default.
- *Set 0.5 ms Timer Resolution* renamed to **Allow Global Timer Resolution (Windows 11)** — it allows system-wide timer requests, it doesn't set a resolution.
- Driver keys with a `*` in their name (`Ndi\params\*EEE`) are read literally.
- New README (English first, German linked), screenshots, MIT license, security policy.

## [1.0] — 2026-10-15

The first public release — Windows & gaming optimizer in a single PowerShell script.

- **111 tweaks in 8 categories**, each with its own revert to the Windows default; 101 with a live status check read straight from Windows.
- **Drift check** at every start: offers to re-apply what a Windows update switched back.
- **Safety net** — restore point and `.reg` backup of every affected key; SHA256-checked installer.
- **Presets** Minimal / Balanced / Aggressive; dashboard (score, refresh-rate check, live monitor, ping test, snapshot & compare), BIOS Guide for 16 platforms, Startup Manager, Services, Backups & Log; English and German.

<details>
<summary><b>Development log — from the first upload to 1.0</b> (one or two lines per round)</summary>

#### Internal versions · May – September 2026

- **First uploads** (2026-05-11) — *WinTweaker* becomes GameOptimizerPro: a WPF window with checkboxes and the one-line installer.
- **Internal 1.1 – 1.1.1** — performance tweaks, the BIOS Guide tab, a dashboard, network tweaks and a ping test; the English README becomes the main one.
- **Installer hardening** — LF line endings pinned via `.gitattributes`, the canonical repository URL.
- **Internal 1.2.0 – 1.2.1** — seven WinUtil essentials, an asynchronous ping test (latency, packet loss, jitter).
- **Internal 1.3.0 – 1.3.3** — Deep Clean, the live resource monitor, seven quality-of-life tweaks, code-review fixes, the monitor's background thread closed cleanly.
- **Internal 1.4.0 – 1.4.3** — presets, the version from one variable, AM4 / AM5 BIOS settings, fixes for non-English Windows (icacls SID, Ultimate Performance), the text & image generation AI tweak, status accuracy from two code reviews.
- **1.0** (2026-09-04) — version reset for the public release; TCP auto-tuning check, TDR revert, the last German dialogs translated.

#### Hardening before the tag · September – October 2026

- **Verify ticks** what is already active; review fixes (DNS over IPv6, ULPS on multi-GPU systems, the ping thread).
- **Dashboard** — optimization score, monitor advisor, drift detection against a baseline.
- **Power tweaks on every power scheme**, so they survive a plan switch.
- **Bug hunts 1 and 2** — Ultimate Performance plans piling up, the Balanced revert on non-English Windows, four always-green power checks, a compare crash, NVMe detection, gaps in the backup; an accurate "MB freed".
- **Windows 11 26H2** — Click to Do, the Settings agent, AI in Paint and Notepad.
- **New interface** in the v2.1 style, the BIOS Guide for every common platform, a start twice as fast with a loading screen, the drift prompt no longer asks twice.
- **Two audits** — live status for the Store / Spatial tweaks, three Windows 11 tweaks, honest edition notes; the GPU pick with an enabled iGPU, reverts to real Windows defaults, a safe hosts-file edit.

</details>
