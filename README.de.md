<div align="center">

# ⚡ GameOptimizerPro

**Windows- & Gaming-Optimierer in einem einzigen PowerShell-Skript.**<br>
103 Tweaks — jede Einstellung lässt sich rückgängig machen, und du siehst, welche aktiv sind.

[![Release](https://img.shields.io/github/v/release/FloDePin/GameOptimizerPro?style=flat-square&color=e53935&label=release)](https://github.com/FloDePin/GameOptimizerPro/releases/latest)
[![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows)](#-voraussetzungen)
[![PowerShell 5.1](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=flat-square&logo=powershell&logoColor=white)](#-voraussetzungen)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-2ea043?style=flat-square)](LICENSE)

[English](README.md) · **Deutsch**

<img src="docs/screenshots/dashboard.png" alt="GameOptimizerPro Dashboard: Hardware, Optimierungs-Score, Live-Monitor" width="900">

</div>

## 🚀 Schnellstart

**PowerShell** öffnen und einfügen:

```powershell
irm https://raw.githubusercontent.com/FloDePin/GameOptimizerPro/main/install.ps1 | iex
```

Der Installer lädt das Skript, prüft seine SHA256-Prüfsumme gegen [CHECKSUMS.txt](CHECKSUMS.txt) und startet es mit Administratorrechten (Windows fragt einmal nach). **Geändert wird erst, wenn du auf _Apply selected_ klickst** — und vorher speichert das Tool ein Registry-Backup (plus einen Wiederherstellungspunkt, sobald Apps entfernt werden — ist der Computerschutz aus, fragt das Tool vorher).

<details>
<summary><b>Lieber erst das Skript lesen, bevor es läuft?</b></summary>

```powershell
irm https://raw.githubusercontent.com/FloDePin/GameOptimizerPro/main/GameOptimizerPro.ps1 -OutFile GameOptimizerPro.ps1
Get-FileHash .\GameOptimizerPro.ps1 -Algorithm SHA256    # muss zu CHECKSUMS.txt passen
# danach in einer PowerShell, die als Administrator geöffnet ist:
powershell -ExecutionPolicy Bypass -File .\GameOptimizerPro.ps1
```

</details>

## ✨ Was GameOptimizerPro ausmacht

- ↩️ **Jede Einstellung lässt sich rückgängig machen** — jeder Tweak, der eine Einstellung ändert, hat ein eigenes Revert zum Windows-Standard oder zu deinem eigenen früheren Wert, wo du einen eingestellt hattest (Größe der Auslagerungsdatei, Energieplan und seine Zeiten, DNS-Server, Netzwerkadapter, Dienste, Telemetrie-Aufgaben, Standort, Boot-Timer, Ordneransichten, Soundschema, visuelle Effekte) — alles, was das Tool angewendet hat, auf einmal (*Revert all*; was du selbst eingestellt hast, bleibt) oder nur die angehakten (*Revert selected*). Nur zwei Arten gehen in eine Richtung: die 5 App-Entfernungen (sie kommen über den Microsoft Store oder die Systemwiederherstellung zurück, OneDrive über seinen Installer, Recall über die Windows-Features) und die 10 Bereinigungen (gelöschte Dateien bleiben gelöscht — die Frage vor dem *Apply* nennt jede, die Dateien löscht).
- 🟢 **Du siehst, was aktiv ist** — 93 Tweaks haben einen Live-Status, direkt aus Windows gelesen (Registry, Dienste, Energieplan), nicht aus einer Liste dessen, was du mal angeklickt hast. Die übrigen 10 sind die einmaligen Bereinigungen, bei denen es danach nichts zu prüfen gibt.
- 🔄 **Merkt, wenn Windows Tweaks zurücksetzt** — Updates stellen gern Dinge zurück. Beim Start vergleicht das Tool mit deinem letzten Apply und bietet an, Zurückgesetztes neu anzuwenden.
- 🛟 **Sicherheitsnetz vor jeder Änderung** — ein `.reg`-Backup aller betroffenen Schlüssel vor jedem Apply und Revert, dazu ein Systemwiederherstellungspunkt, sobald Apps entfernt werden.
- 🧾 **Ehrliche Beschreibungen** — jeder Tweak sagt, was er tut, was er kostet und wo Windows ihn ignoriert (z. B. Richtlinien, die nur auf Enterprise / Education wirken).
- 🌍 **Englisch & Deutsch** — alle Tweak-Beschreibungen, der komplette BIOS Guide und die Erklärungen auf jeder Seite (Dashboard, Presets, Backups, Dienste, Autostart-Manager), live umschaltbar. Namen und Schaltflächen bleiben englisch.

## 📸 Screenshots

<table>
<tr>
<td width="50%"><img src="docs/screenshots/tweaks.png" alt="Tweak-Liste"><br><sub><b>Tweaks</b> — Status-Punkt, Badges und Beschreibung bei jedem Tweak; Suche über alle Kategorien</sub></td>
<td width="50%"><img src="docs/screenshots/presets.png" alt="Presets"><br><sub><b>Presets</b> — Minimal, Balanced, Aggressive mit Vorschau, was schon aktiv ist</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/bios-de.png" alt="BIOS Guide auf Deutsch"><br><sub><b>BIOS Guide</b> — deine Plattform vorausgewählt, Menüpfad für deinen Board-Hersteller, Live-Check von EXPO/XMP, ReBAR, CSM, Secure Boot</sub></td>
<td width="50%"><img src="docs/screenshots/backups.png" alt="Backups und Log"><br><sub><b>Backups & Log</b> — Registry-Backups, Systemwiederherstellung, Revert all und Log an einem Ort</sub></td>
</tr>
</table>

<sub>Namen und Schaltflächen sind englisch; die Beschreibungen der Tweaks, der BIOS Guide und die Erklärungen auf allen Seiten schalten mit „Info: DE“ auf Deutsch um.</sub>

## 🧰 Was drin ist

| Kategorie | Tweaks | Beispiele |
|---|:---:|---|
| 🪟 Windows | 51 | Debloat (Copilot, Recall, OneDrive, still nachinstallierte Vorschlags-Apps, Tipps & Werbung), Telemetrie & Datenschutz, die Windows-KI-Schalter, Windows-Update-Steuerung, Hintergrund-Apps, Ultimate Performance, Timer (Dynamic Tick), Komfort |
| 🎮 Gaming | 7 | Spielmodus, MMCSS, CPU-Priorität, Vollbildoptimierungen, der Windows-Schalter für GPU-Planung (HAGS), Shader-Cache |
| 🌐 Netzwerk | 11 | Nagle, LSO, Network Throttling, DNS (Cloudflare / Google, IPv4 + IPv6), TCP-Auto-Tuning, Energy-Efficient Ethernet, Interrupt Moderation, Energiesparen der Adapter |
| 💾 RAM & Speicher | 14 | Auslagerungsdatei, Speicherkomprimierung, TRIM, Schreibcache, Ruhezustand + **Deep Clean** (6 Bereinigungen) |
| 🪟 Windows 11 | 7 | Klassisches Kontextmenü, Taskleiste links, Widgets, Start-Empfehlungen, Task beenden, Dynamische Beleuchtung |
| 🔊 Audio | 4 | Audioverbesserungen, MMCSS-Audio, Priorität des Audiodienstes, Soundschema |
| ⚡ Energie | 9 | USB- / USB-3- / PCIe-Energiesparen, Festplatten- und System-Standby, Weck-Timer, Bildschirm-Timeout, CPU-Min / -Max |

<details>
<summary><b>Alle 103 Tweaks anzeigen</b> (Namen wie in der Oberfläche)</summary>

**🪟 Windows (51)**

- *Bloatware:* Remove Xbox Apps · Remove Copilot · Remove OneDrive · Remove Windows Recall · Remove Other Bloatware · Stop Auto-Installed Suggested Apps · Disable Tips, Ads & Suggestions · Stop OneDrive Folder Backup · Disable Get Started & Copilot Sign-in Screens
- *Privacy:* Disable Telemetry & Data Collection · Disable Activity History · Disable Advertising ID · Disable Text & Image Generation (AI) · Disable Click to Do & Settings Agent (AI) · Disable AI in Paint & Notepad · Disable Location Tracking · Block Telemetry Hosts (hosts file) · Disable Scheduled Telemetry Tasks · Disable Input & Speech Data Collection · Disable Remote Assistance
- *Performance:* Ultimate Performance Plan · Disable Dynamic Tick (bcdedit) · Allow Global Timer Resolution (Windows 11) · Disable Prefetch & Superfetch · Optimize Visual Effects (Performance Mode) · Disable Startup App Delay · Disable Windows Search Indexing · Disable Power Throttling · Disable Bing in Windows Search · Process Count Reduction (Svchost) · Block Background Apps (Policy) · Stop Background Apps (All Editions)
- *Windows Update:* Exclude Drivers from Windows Update · Hold Feature Updates (Stay on Current Version) · Disable Automatic Windows Updates
- *CTT Essentials:* Disable Consumer Features · Disable Windows Platform Binary Table (WPBT) · Disable File Explorer Automatic Folder Discovery · Run Disk Cleanup
- *Quality of Life:* Show File Extensions · Show Hidden Files · Disable Reserved Storage · Disable Storage Sense · Num Lock on Startup · Disable Lock Screen · Enable Long Paths
- *Mouse & UI:* Disable Mouse Acceleration · Disable Sticky Keys · Enable Dark Mode · Disable Transparency Effects · Alt+Tab Without Browser Tabs

**🎮 Gaming (7)**

- *In-Game Boosts:* Enable Game Mode · Disable Xbox Game Bar · CPU Priority for Games (Win32Priority) · MMCSS Gaming Profile (High Priority) · Disable Fullscreen Optimizations
- *Graphics:* Enable Hardware-Accelerated GPU Scheduling (HAGS) · Clear Shader Cache

**🌐 Netzwerk (11)**

- *Latency:* Disable Nagle's Algorithm (TCPNoDelay) · Disable Large Send Offload (LSO) · Disable Network Throttling Index
- *DNS:* Set DNS to Cloudflare (1.1.1.1) · Set DNS to Google (8.8.8.8) · Flush DNS Cache
- *TCP:* Disable TCP Auto-Tuning
- *Adapter:* Disable Network Adapter Power Saving · Disable Delivery Optimization (P2P Windows Update) · Disable Energy-Efficient Ethernet · Disable Interrupt Moderation

**💾 RAM & Speicher (14)**

- *Page File:* Optimize PageFile (System Managed) · Clear PageFile on Shutdown
- *Memory:* Disable Memory Compression
- *SSD & NVMe:* Enable SSD TRIM · Disable Scheduled Defragmentation · Disable Write-Cache Buffer Flushing
- *Maintenance:* Disable Hibernation · Clean Temp Files
- *Deep Clean:* Clean Browser Caches · Clean Windows Update Cache · Clean Thumbnail Cache · Empty Recycle Bin · Clean Prefetch Data · Clean System Logs & Crash Dumps

**🪟 Windows 11 (7)**

- *Taskbar & Shell:* Restore Classic Right-Click Menu · Left-Align Taskbar · Disable Widgets · Enable End Task in Taskbar
- *Start Menu:* Disable Recommended in Start Menu
- *Window Management:* Disable Snap Layout Hover Menu
- *Devices:* Disable Dynamic Lighting

**🔊 Audio (4)**

- *Latency & Quality:* Disable Audio Enhancements · Optimize MMCSS Audio Profile · Set Audio Service High Priority
- *System Sounds:* Disable Windows Sound Scheme

**⚡ Energie (9)**

- *USB & PCI:* Disable USB Selective Suspend · Disable USB 3 Link Power Management · Disable PCI-E Link State Power Management
- *Storage:* Disable Hard Disk Sleep
- *Display:* Set Display Sleep = 15 Minutes
- *Sleep:* Disable Sleep (System) · Disable Wake Timers
- *CPU:* CPU Minimum Processor State = 100% · CPU Maximum Processor State = 100%

</details>

### 🎚️ Presets

| Preset | Tweaks | Für wen |
|---|:---:|---|
| 🟢 **Minimal** | 16 | Sichere Grundlagen: Datenschutz, Gaming-Priorität, Netzwerk-Latenz. Keine App-Entfernung — ideal für den ersten Lauf. |
| 🟠 **Balanced** | 64 | Minimal + Ultimate Performance, Timer- und Audio-Tweaks, GPU-Planung (HAGS), leichtes Debloat (Copilot, Recall, Tipps & Werbung) und die Windows-KI- und Datenschutz-Schalter. Die empfohlene Allround-Einstellung. |
| 🔴 **Aggressive** | 80 | Balanced und dazu das Entfernen von Xbox-Apps und OneDrive, keine Store-Apps im Hintergrund, keine Treiber über Windows Update, kein Standby und kein Ruhezustand, keine Windows-Suchindizierung, kein Sperrbildschirm, keine Speicherkomprimierung, die Telemetrie-Sperre in der hosts-Datei und ein paar kleinere. Für erfahrene Nutzer. Ein Tweak, den Microsoft als Einstellung zur Fehlersuche beschreibt (Dynamic Tick), *Disable Write-Cache Buffer Flushing* (Datenverlust möglich) und zwei, die laut Microsoft eher bremsen oder nichts bringen (Prefetch / SysMain aus, Vollbildoptimierungen aus), sind in keinem Preset. |

Ein Preset setzt nur die Haken — du prüfst die Liste und klickst selbst auf **Apply selected**. Schon aktive Tweaks bleiben, wie sie sind. Bewusst in keinem Preset: die 10 einmaligen Bereinigungen, automatische Windows-Updates oder TCP-Auto-Tuning abschalten, die geplante Laufwerksoptimierung, Funktionsupdates anhalten, die DNS-Anbieter und ein paar Geschmacksfragen.

### 🛠️ Werkzeuge

- 📊 **Dashboard** — Hardware-Überblick, Optimierungs-Score (gemessen am empfohlenen Preset Balanced), Hinweis auf eine neuere Version, Check der Bildwiederholrate, mit NVIDIA-Grafikkarte ein Check, ob G-Sync, V-Sync und FPS-Limit im Treiber zum Hauptmonitor passen (nur Anzeige, am Treiber wird nichts geändert), Live-Monitor für CPU / RAM / Datenträger / Netzwerk, Ping-Test (Latenz, Paketverlust, Jitter), Snapshot & Vergleich (bleibt nach einem Neustart erhalten, z. B. über ein Windows-Update hinweg)
- 🔧 **BIOS Guide** — 15 Plattformen (AM5, AM4, Intel LGA1851 / 1700 / 1200 / 1151) und eine allgemeine Liste für alle anderen, Menüpfade für ASUS, MSI, Gigabyte und ASRock, Live-Check von EXPO/XMP, Resizable BAR, CSM und Secure Boot. Nur lesend: das BIOS stellst du selbst um
- 🚀 **Autostart-Manager** — Run-Schlüssel, Autostart-Ordner und die Autostart-Aufgaben von Store-Apps, deaktivieren / aktivieren wie im Task-Manager, nichts wird gelöscht; dazu die Startverzögerung, wo Windows eine gemessen hat
- ⚙️ **Dienste** — fragt nach, bevor kritische Dienste wie Windows Update, BITS oder die Druckwarteschlange angefasst werden; *Aktivieren* stellt die vorherige Starteinstellung wieder her
- 🗄️ **Backups & Log** — Registry-Backups, Systemwiederherstellung, Revert all, Log-Datei
- 💾 **Eigene Auswahl** — angehakte Tweaks als Textdatei speichern (Seite Presets) und nach einer Neuinstallation oder auf einem zweiten PC wieder anhaken

## 🛡️ Sicherheit

- **Registry-Backup** vor jedem Apply und Revert — die `.reg`-Dateien liegen in `%LOCALAPPDATA%\GameOptimizerPro\RegistryBackups` (die neuesten 20 dieses Tools und das allererste, je rund 3 MB). Ein Doppelklick schreibt die gesicherten Werte zurück; `_remove-new-keys.reg` löscht Schlüssel, die es vorher noch nicht gab. Lässt sich das Backup nicht vollständig speichern, fragt das Tool, bevor es etwas ändert. **Ein Wiederherstellungspunkt** kommt dazu, sobald ein Apply Apps entfernt
- **Was ein Revert nicht zurückholt** — entfernte Apps (OneDrive, Xbox, …) und die Dateien, die die Bereinigungen gelöscht haben. Apps kommen über den Microsoft Store (OneDrive: sein Installer, Recall: die Windows-Features) oder die Systemwiederherstellung zurück; ist der Computerschutz aus, fragt das Tool, bevor es etwas entfernt. Diese Tweaks sind mit *removes app* markiert. Gelöschte Dateien bleiben gelöscht
- **SHA256-Kette** — `install.ps1` startet nur ein Skript, dessen Prüfsumme zu [CHECKSUMS.txt](CHECKSUMS.txt) passt, und zwar genau diese Bytes aus einem Ordner, in den nur Administratoren schreiben dürfen
- **Kein Hintergrundprozess, keine Telemetrie** — die Prüfung auf zurückgesetzte Tweaks läuft nur, wenn du das Tool startest. Von selbst stellt das Tool nur eine Netzwerkanfrage: beim Start ein Blick auf GitHub, ob es eine neuere Version gibt (gesendet wird nichts). Der Ping-Test läuft nur, wenn du ihn anklickst
- **Open Source** — eine lesbare PowerShell-Datei; jede Aktion steht im Log `%TEMP%\GameOptimizerPro_*.log`

## 📋 Voraussetzungen

- **Windows 11** oder **Windows 10 22H2** (reine Windows-11-Tweaks sind unter Windows 10 ausgegraut; Richtlinien, die Windows Home oder Pro ignoriert, sind dort ausgegraut und mit *Pro and up* / *Enterprise only* markiert)
- **Windows PowerShell 5.1** — in Windows enthalten (aus PowerShell 7 gestartet, öffnet sich das Tool dort neu)
- **Administratorrechte** — der Installer fragt danach

## ❓ Häufige Fragen

<details>
<summary><b>Wie mache ich alles rückgängig?</b></summary>

**Backups & Log → Revert all** setzt jede Einstellung, die GameOptimizerPro geändert hat, auf den Windows-Standard zurück (oder auf deinen eigenen früheren Wert, wo einer gemerkt wurde); was du selbst eingestellt hast, bleibt. Entfernte Apps kommen über den Microsoft Store (OneDrive: sein Installer, Recall: die Windows-Features) oder den Wiederherstellungspunkt *GameOptimizerPro Backup* (angelegt vor App-Entfernungen) in der Windows-Systemwiederherstellung zurück. Was die Bereinigungen gelöscht haben, bleibt gelöscht.
</details>

<details>
<summary><b>Manche Tweaks haben einen grauen Punkt statt eines grünen oder leeren.</b></summary>

Grau heißt: Es gibt nichts Bleibendes zu prüfen (einmalige Bereinigungen), der Tweak passt nicht zu diesem PC (zum Beispiel ein Netzwerkadapter ohne diese Einstellung) oder Windows kann den Status gerade nicht melden — zum Beispiel während Updates installiert werden. Die Zähler führen einmalige Aktionen und „n/a“ getrennt auf. **Verify status** prüft erneut.
</details>

<details>
<summary><b>Microsoft Defender meldet „HostsFileHijack“.</b></summary>

Das kommt von *Block Telemetry Hosts* (im Aggressive-Preset): Defender meldet hosts-Einträge, die Microsoft-Server blockieren. In Defender zulassen oder den Tweak zurücksetzen — die anderen Telemetrie-Tweaks wirken auch ohne ihn.
</details>

<details>
<summary><b>„Die Ausführung von Skripts ist auf diesem System deaktiviert“.</b></summary>

Passiert nur, wenn du die `.ps1`-Datei direkt startest. Dann `powershell -ExecutionPolicy Bypass -File .\GameOptimizerPro.ps1` verwenden — der Einzeiler oben ist davon nicht betroffen.
</details>

## 🧩 Auch von FloDePin

[**GameOptimizerPro v2**](https://github.com/FloDePin/GameOptimizerPro-v2) — eine eigenständige Desktop-App (Python) mit GPU-Auto-Tuner zum Übertakten und Undervolten über MSI Afterburner.

## 🤝 Feedback

Einen Fehler gefunden oder eine Idee? Öffne ein [Issue](https://github.com/FloDePin/GameOptimizerPro/issues) — bei Fehlern bitte die Windows-Version und die Log-Datei (`%TEMP%\GameOptimizerPro_*.log`) mitschicken. Was sich in jeder Version geändert hat: [CHANGELOG.md](CHANGELOG.md). Ein Sicherheitsproblem? Bitte vertraulich melden — siehe [SECURITY.md](SECURITY.md).

## 📄 Lizenz

[MIT](LICENSE) © FloDePin — Nutzung auf eigene Gefahr. Lies die Beschreibungen, bevor du Tweaks anwendest; ein Registry-Backup wird automatisch gespeichert, vor App-Entfernungen zusätzlich ein Wiederherstellungspunkt.
