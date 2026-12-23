<p align="center">
  <img src="docs/banner.svg" alt="RadSuggest: a Word line with the suggestion bar just above the caret" width="100%">
</p>

<p align="center">
  <img alt="C#" src="https://img.shields.io/badge/C%23-.NET%20Framework%204.6.2-512BD4?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-7%20%7C%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
  <img alt="Word" src="https://img.shields.io/badge/Microsoft%20Word-2007%E2%80%93365-2B579A?style=flat-square&logo=microsoftword&logoColor=white">
  <img alt="Offline" src="https://img.shields.io/badge/works-fully%20offline-2E7D32?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.2-3DA5FF?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.ar.md">العربية</a></p>

<p align="center"><a href="#-see-it-in-word">See it in Word</a> · <a href="#-highlights">Highlights</a> · <a href="#-features">Features</a> · <a href="#-results">Results</a> · <a href="#-built-with">Built with</a></p>

---

**RadSuggest** helps doctors write their reports faster. While the doctor types in Microsoft Word, a small bar just above the cursor offers the next word or the rest of the sentence, taken from the reports that doctor has already written. One key accepts it. It knows which exam is being reported and which section the doctor is in, and it keeps learning the doctor's own wording every day.

It started in radiology and ships with radiology knowledge, but it learns from any doctor's own Word reports, so it fits any specialty. It replaces Windows' built-in text suggestions, looks exactly like them, and is used daily by doctors at more than five medical centers.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/stats-en-dark.svg">
    <img src="docs/visuals/stats-en-light.svg" alt="Key numbers" width="100%">
  </picture>
</p>


## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/play-dark.svg"><img src="docs/visuals/icons/play-light.svg" width="22" height="22" alt=""></picture> See it in Word

Real screenshots of RadSuggest running in Word on three documents. The doctor types a few letters and presses Tab, and the suggestion completes the word or the whole phrase. Names and patients are made up for the demo.

<p align="center"><img src="docs/visuals/screens/rad-word-us-bar.png" alt="Ultrasound report: N then Tab writes Normal abdominal and pelvic" width="100%"></p>
<p align="center"><sub>Ultrasound report: 75% of the text came from suggestions.</sub></p>

<table><tr><td width="50%" align="center"><img src="docs/visuals/screens/rad-word-dental-bar.png" alt="Dental X-ray report: 78% from suggestions"><br><sub>Dental X-ray report: 78% from suggestions</sub></td><td width="50%" align="center"><img src="docs/visuals/screens/rad-word-rx-bar.png" alt="Prescription: 72% from suggestions"><br><sub>Prescription: 72% from suggestions</sub></td></tr></table>

<details>
<summary>Show the finished documents</summary>

<p align="center"><img src="docs/visuals/screens/rad-word-us-final.png" alt="Finished ultrasound report" width="100%"></p>

<p align="center"><img src="docs/visuals/screens/rad-word-dental-final.png" alt="Finished dental report" width="100%"></p>

<p align="center"><img src="docs/visuals/screens/rad-word-rx-final.png" alt="Finished prescription" width="100%"></p>

</details>


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/compare-en-dark.svg">
    <img src="docs/visuals/compare-en-light.svg" alt="100 keystrokes without, 29 with RadSuggest" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/target-dark.svg"><img src="docs/visuals/icons/target-light.svg" width="22" height="22" alt=""></picture> Highlights

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n1-dark.svg"><img src="docs/visuals/icons/n1-light.svg" width="24" height="24" alt=""></picture><br>
<b>About 70% less typing</b><br>
Measured on 1,404 real reports the program had never seen.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n2-dark.svg"><img src="docs/visuals/icons/n2-light.svg" width="24" height="24" alt=""></picture><br>
<b>Fits any specialty</b><br>
Add the folders of your own reports, whatever your field, and it learns your terms and phrasing from them, then keeps learning from every new report.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n3-dark.svg"><img src="docs/visuals/icons/n3-light.svg" width="24" height="24" alt=""></picture><br>
<b>Speaks radiology out of the box</b><br>
Terms like *hypoechoic*, *echotexture* and *corticomedullary* come up after two letters, and a thyroid report gets different suggestions from a CT brain.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n4-dark.svg"><img src="docs/visuals/icons/n4-light.svg" width="24" height="24" alt=""></picture><br>
<b>Learns each doctor</b><br>
Every finished sentence teaches it the doctor's own phrasing.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n5-dark.svg"><img src="docs/visuals/icons/n5-light.svg" width="24" height="24" alt=""></picture><br>
<b>Private by design</b><br>
Patient names and dates never enter what it learns, and nothing leaves the PC.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n6-dark.svg"><img src="docs/visuals/icons/n6-light.svg" width="24" height="24" alt=""></picture><br>
<b>Fits any clinic PC</b><br>
Works with Word 2007 to 365 on Windows 7, 10 and 11.
</td>
</tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/learn-en-dark.svg">
    <img src="docs/visuals/learn-en-light.svg" alt="How RadSuggest learns" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/grid-dark.svg"><img src="docs/visuals/icons/grid-light.svg" width="22" height="22" alt=""></picture> Features

### Suggestions while you type

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/typing-en-dark.svg">
    <img src="docs/visuals/typing-en-light.svg" alt="RadSuggest in Word" width="100%">
  </picture>
</p>


- **Next word or whole phrase:** the bar offers single words and complete phrases such as "normal in size and echotexture".
- **Understands the context:** suggestions change with the exam type (abdomen, thyroid, breast, CT, Doppler, X-ray and more) and the section (Liver, Kidneys, Impression…).
- **Corrects common slips:** frequent misspellings such as *thryoid* or *calcular* are offered back in the correct form.
- **Looks like Windows 11** and follows light and dark mode, so it feels part of the system.
- **Appears after one sentence:** a new word the doctor writes becomes a suggestion right away, unless it looks like a typo.

### Keyboard control

| Key | Action |
|---|---|
| <kbd>Tab</kbd> | Accept the first suggestion |
| <kbd>↑</kbd> | Move into the bar to choose another suggestion |
| <kbd>←</kbd> <kbd>→</kbd> | Move between suggestions |
| <kbd>Enter</kbd>, <kbd>Space</kbd>, <kbd>Tab</kbd> | Accept the chosen suggestion |
| <kbd>Ctrl</kbd> + <kbd>→</kbd> | Accept only the next word of a phrase |
| <kbd>Shift</kbd> + <kbd>Delete</kbd> | Never suggest this again |
| <kbd>Esc</kbd>, <kbd>↓</kbd> | Hide the bar |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Pause or resume suggestions |

Typing in a Word table keeps <kbd>Tab</kbd> for moving between cells.

### Learns from the doctor

- **Starts with the doctor's own reports:** point it at the folders of old reports and templates in any specialty, and it learns from all of them.
- **Keeps learning while you work:** every finished sentence adds to its knowledge.
- **Knowledge only grows:** adding a folder, importing, or updating the program adds to what it knows and never erases it.
- **Watched folders:** new reports saved in a watched folder are learned automatically. Watching can be paused, and a folder can be removed.
- **Removed suggestions:** anything blocked with `Shift + Delete` is listed and can be brought back.

### Knowledge that moves between PCs

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/sync-en-dark.svg">
    <img src="docs/visuals/sync-en-light.svg" alt="Knowledge moves between PCs" width="100%">
  </picture>
</p>


- **Export** everything the program knows to one file, and **import** it on another PC. Imports merge with what's already there, and the same file never counts twice.
- A doctor working in two centers keeps one consistent set of suggestions on both machines.

<p align="center"><img src="docs/visuals/screens/rad-knowledge.png" alt="Knowledge manager" width="520"></p>

### Backups

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/backup-en-dark.svg">
    <img src="docs/visuals/backup-en-light.svg" alt="Automatic backups" width="100%">
  </picture>
</p>


- **Automatic regular backups** of all knowledge.
- **Optional copy outside the PC**, to a USB stick or OneDrive.
- **Restore** any backup in two clicks. If a file is damaged, the last good backup loads automatically.
- Survives power cuts, crashes and full disks without losing what it learned.

### Works everywhere, stays out of the way

- **Microsoft Word 2007 to 365**, 32- and 64-bit, plus other programs.
- **Excluded programs:** list apps where suggestions should never appear (WhatsApp, for example).
- **Never in password fields.**
- Works with the **on-screen touch keyboard**.
- **Starts with Windows** and waits in the tray.

### Control panel

- **Today's progress:** suggestions accepted and keystrokes saved today.
- Knowledge status: number of terms, sources, last update and last backup.
- Pause, resume, start with Windows, open the data folder, user guide.
- **Problem report** for support, saved to the desktop, with no report text or patient data in it.
- A one-hour diagnostic mode for hard-to-reproduce problems.

<p align="center"><img src="docs/visuals/screens/rad-panel.png" alt="Control panel" width="520"></p>

### Easy to install

- One installer for Windows 7, 10 and 11.
- An offline pack of prerequisites for older Windows 7 PCs without internet.
- A full Arabic user guide included.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/chart-dark.svg"><img src="docs/visuals/icons/chart-light.svg" width="22" height="22" alt=""></picture> Results

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/speed-en-dark.svg">
    <img src="docs/visuals/speed-en-light.svg" alt="RadSuggest in numbers" width="100%">
  </picture>
</p>


Measured by training on 90% of the reports and then typing the other 10% key by key.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/results-en-dark.svg">
    <img src="docs/visuals/results-en-light.svg" alt="Keystrokes saved by exam" width="100%">
  </picture>
</p>

<details>
<summary>Show the table</summary>

| Exam | Keystrokes saved |
|---|---:|
| Abdomen and pelvis (child) | 77.0% |
| Doppler | 75.0% |
| Abdomen and pelvis (male / female) | 74.7% / 74.6% |
| Scrotal | 72.8% |
| Breast | 72.7% |
| Thyroid | 69.8% |
| X-ray | 69.8% |
| CT | 69.4% |
| Musculoskeletal | 67.3% |
| Obstetric | 67.1% |
| **All exams** | **70.7%** |

</details>

The first suggestion is the right next word half the time (49.9%), and one of the first three is right 68.1% of the time.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/layers-dark.svg"><img src="docs/visuals/icons/layers-light.svg" width="22" height="22" alt=""></picture> Built with

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,windows&theme=dark">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,windows&theme=light" alt="cs, dotnet, windows" height="48">
  </picture>
</p>


| Area | Technology |
|---|---|
| App | C#, .NET Framework 4.6.2, WinForms and WPF |
| Word integration | Built in-house, for Word 2007 to 365 |
| Language model | Built in-house, trained on each doctor's own reports |
| Quality | 299 automated tests (xUnit), an evaluation tool that measures keystroke savings |
| Installer | Inno Setup |

> [!NOTE]
> RadSuggest is a commercial product, so its source code is private. Patient reports are never stored in the repository.

---

<p align="center"><sub>Designed and built by <a href="https://github.com/HishamSheta">Hisham Sheta</a> · September 2026 · <a href="LICENSE">All rights reserved</a></sub></p>
