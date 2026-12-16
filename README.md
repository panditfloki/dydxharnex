<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/harnex-020/cover-mobile.png">
    <img src="assets/harnex-020/cover.png" width="100%" alt="HarneX 0.2.0 for Apple silicon. Many agents. One workspace. Private preview.">
  </picture>
</p>

<p align="center">
  <strong>Run Claude Code and Codex in parallel. Review their work in one project chat.</strong><br>
  HarneX 0.2.0 is a private preview for Macs with Apple silicon.<br>
  <sub>Download 0.1 free from GitHub. Activation requires a DYDXFX licence.</sub>
</p>

<p align="center">
  <a href="https://github.com/panditfloki/dydxharnex/releases/download/v0.1.59/dydxHarneX-User-0.1.59-arm64.dmg"><img src="assets/harnex-020/mac.png" alt="Download Mac 0.1.59 for Apple silicon, DMG" width="218"></a>
  <a href="https://github.com/panditfloki/dydxharnex/releases/download/v0.1.55/dydxHarneX-User-0.1.55-Setup-x64.exe"><img src="assets/harnex-020/windows.png" alt="Download Windows 0.1.55 for Windows 11 x64, Setup" width="218"></a>
</p>

<p align="center">
  <a href="#project-chats">Project chats</a> &nbsp;·&nbsp;
  <a href="#handoffs">Handoffs</a> &nbsp;·&nbsp;
  <a href="#downloads">Releases</a> &nbsp;·&nbsp;
  <a href="#install-and-update">Install</a>
</p>

## Project chats

**Mac 0.2.0 preview** · Ask two agents to review the same dashboard. Here, Codex has finished checking the layout while Claude Code is still checking accessibility.

<p align="center">
  <a href="assets/harnex-020/projects.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/harnex-020/projects-detail.png">
      <img src="assets/harnex-020/projects.png" alt="HarneX project view showing a frontend review with two child chats. The layout review is complete and the accessibility check is running." width="100%">
    </picture>
  </a>
</p>

<p align="center"><sub>Mac app interface with sample data and simulated agents. Select a screenshot to see the full window.</sub></p>

1. **Open a folder.** Choose the project in **Chats → Projects** to see its sessions.
2. **Assign a task.** In the parent chat, choose **••• → Start below**. Enter a task, select the provider and start it. Repeat for the second check.
3. **Review decisions.** In **Workflows → Needs you**, open a question or approval to answer it in the original chat.

## Handoffs

**Mac 0.2.0 preview** · In a separate example, the test run needs your approval. While you decide, you can queue a review of the accessibility report.

In **Workflows → Add handoff**, select the accessibility task, choose **Review**, then pick a destination chat and provider.

<p align="center">
  <a href="assets/harnex-020/workflows.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/harnex-020/workflows-detail.png">
      <img src="assets/harnex-020/workflows.png" alt="Workflows showing an approval to run local tests and a queued review from Accessibility checks to Session notes." width="100%">
    </picture>
  </a>
</p>

<p align="center"><sub>The dashboard task is interrupted. The review will start once the accessibility report and destination chat are ready.</sub></p>

Here the report goes to a new child chat under **Session notes**. Before queuing a handoff, check which provider will receive the report. Each request can use provider quota.

## Downloads

**0.2.0 is a private Mac preview.** There is no public 0.2 installer or automatic upgrade from 0.1. Keep your current installation and profile.

Anyone can download the 0.1 installers from GitHub without paying. To activate the app, use the email address and licence key issued by DYDXFX. Model access is separate.

- **[Mac 0.1.59 · Download DMG](https://github.com/panditfloki/dydxharnex/releases/download/v0.1.59/dydxHarneX-User-0.1.59-arm64.dmg)** for Apple silicon with macOS 12 or later. The app is ad hoc signed and has not been notarized by Apple. [Release notes and checksums](https://github.com/panditfloki/dydxharnex/releases/tag/v0.1.59)
- **[Windows 0.1.55 · Download Setup](https://github.com/panditfloki/dydxharnex/releases/download/v0.1.55/dydxHarneX-User-0.1.55-Setup-x64.exe)** for Windows 11 x64. This installer is unsigned. [Release notes and checksums](https://github.com/panditfloki/dydxharnex/releases/tag/v0.1.55)

Mac 0.1.59 has known issues with saving, recovery and device settings. Read the [full list of limitations](https://github.com/panditfloki/dydxharnex/releases/tag/v0.1.59) before using it for important work.

## Install and update

Save your work, quit HarneX and compare the file’s SHA-256 with the checksum for that exact release. If the values differ, stop. Keep operating system protections enabled.

<details>
<summary><strong>Mac · Install or update 0.1.59</strong></summary>

~~~sh
shasum -a 256 ~/Downloads/dydxHarneX-User-0.1.59-arm64.dmg
~~~

Open the DMG, drag **dydxHarneX User** into **Applications** and eject the disk. Open the app and activate it with your issued licence. You can defer optional permissions until you need them.

On an existing 0.1 installation, use **Check for Updates** and check the offered version before restarting. If the updater cannot offer 0.1.59, save your work, quit the app and use the versioned DMG above. Keep your existing profile.

</details>

<details>
<summary><strong>Windows · Install or update 0.1.55</strong></summary>

~~~powershell
Get-FileHash -Algorithm SHA256 "$env:USERPROFILE\Downloads\dydxHarneX-User-0.1.55-Setup-x64.exe"
~~~

Run the versioned Setup file and follow the prompts. Open **dydxHarneX User** from the Start menu. Use this manual installer for 0.1.55, including upgrades from 0.1.51. The Windows update feed still points to 0.1.51.

</details>

[Full 0.1 guide](https://github.com/panditfloki/dydxharnex/blob/b59a6bafe079fb64542f0d36d2e7c230c3d01d4b/README.md) · [All releases](https://github.com/panditfloki/dydxharnex/releases) · [GitLab mirror](https://gitlab.com/panditftw/dydxharnex/-/releases)

## Data and access

- **Projects** stay in the folders you open. Chats and settings use a local profile. The 0.2 preview does not import your 0.1 data.
- **Providers** can receive prompts, relevant code and reports you share. In 0.2, sign in under **Settings → Work → Providers**. Each provider applies its own terms, usage limits and charges.
- **Software licence.** This repository distributes HarneX release files. The software is proprietary and requires a separate licence. See the [licence notice](LICENSE).

[Product website](https://www.dydxfx.com/harnex/) · [Privacy policy](https://www.dydxfx.com/harnex/privacy.html) · [Terms](https://www.dydxfx.com/harnex/terms.html)

<p align="center"><sub>© 2026 dydxfx · <a href="https://dydxfx.com">dydxfx.com</a></sub></p>
