<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/harnex-020/cover-mobile.png">
    <img src="assets/harnex-020/cover.png" width="100%" alt="HarneX 0.2.0 for Apple silicon. Many agents. One workspace. Public beta.">
  </picture>
</p>

<p align="center">
  <strong>Run Claude Code and Codex in parallel. Review their work in one project chat.</strong><br>
  HarneX 0.2.3 is a free public beta for Apple silicon Macs running macOS 13 or later.<br>
  <sub>Updating from 0.1? Back up your chats first. The new workspace starts with a separate profile.</sub>
</p>

<p align="center">
  <a href="https://github.com/panditfloki/dydxharnex/releases/download/v0.2.3/dydxHarneX-User-0.2.3-arm64.dmg"><img src="assets/harnex-020/mac.png" alt="Download Mac 0.2.3 for Apple silicon, DMG" width="218"></a>
  <a href="https://github.com/panditfloki/dydxharnex/releases/download/v0.1.55/dydxHarneX-User-0.1.55-Setup-x64.exe"><img src="assets/harnex-020/windows.png" alt="Download Windows 0.1.55 for Windows 11 x64, Setup" width="218"></a>
</p>

<p align="center">
  <a href="#project-chats">Project chats</a> &nbsp;·&nbsp;
  <a href="#handoffs">Handoffs</a> &nbsp;·&nbsp;
  <a href="#downloads">Releases</a> &nbsp;·&nbsp;
  <a href="#install-and-update">Install</a>
</p>

## Project chats

**Mac 0.2.0 beta** · Ask two agents to review the same dashboard. Here, Codex has finished checking the layout while Claude Code is still checking accessibility.

<p align="center">
  <a href="assets/harnex-020/projects.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/harnex-020/projects-detail.png">
      <img src="assets/harnex-020/projects.png" alt="HarneX project view showing a frontend review with two child chats. The layout review is complete and the accessibility check is running." width="100%">
    </picture>
  </a>
</p>

<p align="center"><sub>0.2.0 interface screenshots with sample data and simulated agents. Select a screenshot to see the full window.</sub></p>

1. **Open a folder.** Choose the project in **Chats → Projects** to see its sessions.
2. **Assign a task.** In the parent chat, choose **••• → Start below**. Enter a task, select the provider and start it. Repeat for the second check.
3. **Review decisions.** In **Workflows → Needs you**, open a question or approval to answer it in the original chat.

## Handoffs

**Mac 0.2.0 beta** · In a separate example, the test run needs your approval. While you decide, you can queue a review of the accessibility report.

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

**Mac 0.2.3 is a public beta.** Install this version using the DMG. The signed in-app update remains on 0.2.1. Your existing 0.2 profile stays in place. Export your 0.1 chats before upgrading. They remain in a separate profile and do not migrate automatically.

**New in 0.2.3**

- Choose HarneX Numbers, Ember Knot, Star Map, Silk Wave, Mantra or Nasadiya under **Settings → Appearance → Background**. Turn on **Also in chats** to see the background during conversations.
- Numbers at the bottom now reaches the edge of the chat. The animation picks up while the assistant works and slows down after the reply. Choose Plain for a still background.
- Set the centre and flowing text for Mantra, or choose a passage for Nasadiya. Each background remembers its own text.
- Codex now reads the selected profile's model list. New chats prefer GPT-6.3 Astra when offered, with no custom entry required. Existing valid model choices still take priority. Set a project preference under **Settings → You → Workspaces → New chats start with**.

The Context row shows matching Vault notes for supported chats, including questions in Hindi and English. Hover over a source for its path and match score. You can also review installed skills during setup and restore projects with their chats from Trash.

The Mac beta is free. Sign in to your own AI providers. Their usage limits and charges apply. Windows 0.1.55 still requires a DYDXFX licence.

- **[Mac 0.2.3 · Download DMG](https://github.com/panditfloki/dydxharnex/releases/download/v0.2.3/dydxHarneX-User-0.2.3-arm64.dmg)** for Apple silicon with macOS 13 or later. The app is ad hoc signed and has not been notarized by Apple. [Installer SHA-256](https://github.com/panditfloki/dydxharnex/releases/download/v0.2.3/dydxHarneX-User-0.2.3-arm64.dmg.sha256) · [Release notes](https://github.com/panditfloki/dydxharnex/releases/tag/v0.2.3)
- **[Previous Mac 0.1.59 · Download DMG](https://github.com/panditfloki/dydxharnex/releases/download/v0.1.59/dydxHarneX-User-0.1.59-arm64.dmg)** for Apple silicon with macOS 12 or later. Requires activation. [Known issues and checksums](https://github.com/panditfloki/dydxharnex/releases/tag/v0.1.59)
- **[Windows 0.1.55 · Download Setup](https://github.com/panditfloki/dydxharnex/releases/download/v0.1.55/dydxHarneX-User-0.1.55-Setup-x64.exe)** for Windows 11 x64. This installer is unsigned. [Release notes and checksums](https://github.com/panditfloki/dydxharnex/releases/tag/v0.1.55)

The Mac beta does not include hosted sync, team accounts or cloud backup. Provider login and project recovery still need wider testing.

## Install and update

Save your work, quit HarneX and compare the file’s SHA-256 with the checksum for that exact release. If the values differ, stop. Keep operating system protections enabled.

<details>
<summary><strong>Mac · Install or update 0.2.3</strong></summary>

~~~sh
shasum -a 256 ~/Downloads/dydxHarneX-User-0.2.3-arm64.dmg
~~~

Compare the output with the [installer checksum](https://github.com/panditfloki/dydxharnex/releases/download/v0.2.3/dydxHarneX-User-0.2.3-arm64.dmg.sha256).

`17700e9467da6ca45165ca2d0a5f4e030891a6ef593e105490d7c88cf559b99a`

Open the DMG and drag **dydxHarneX User** into **Applications**. If Finder says the item already exists, quit the User app, move the previous User app into an empty backup folder, then copy the new one. Keep the backup until you confirm the new version works.

Eject the disk and open HarneX from **Applications**. Reopen your project folders. Under **Settings → Work → Providers**, sign in to the providers you use.

To connect your notes, open **Settings → Memory → Notes**. In the **Memory** tab, review **Automatic context**. When enabled, a provider can receive excerpts from relevant notes. Source matches do not confirm that a session was saved.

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

- **Projects** stay in the folders you open. Chats and settings use a local profile. The 0.2 beta does not import your 0.1 data.
- **Providers** can receive prompts, relevant code and reports you share. In 0.2, sign in under **Settings → Work → Providers**. Each provider applies its own terms, usage limits and charges.
- **Software licence.** This repository hosts downloads. The Mac beta is free to use. Older 0.1 builds require activation. See the [licence notice](LICENSE).

[Product website](https://www.dydxfx.com/harnex/) · [Privacy policy](https://www.dydxfx.com/harnex/privacy.html) · [Terms](https://www.dydxfx.com/harnex/terms.html)

<p align="center"><sub>© 2026 dydxfx · <a href="https://dydxfx.com">dydxfx.com</a></sub></p>
