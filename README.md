<p align="center">
  <img src="docs/images/logo.png" width="96" alt="Yotsumeuo logo">
</p>

<h1 align="center">Yotsumeuo</h1>

<p align="center">
  A free plug-in that shows a live Rhino view on the Grasshopper canvas.<br>
  Grasshopper 1 in Rhino 7 (SR38 or later), Rhino 8 (SR38 or later) or Rhino 9 for Windows (x64) · Install from Package Manager
</p>

<p align="center">
  <a href="https://yotsumeuo.com">Website</a> ·
  <a href="https://yotsumeuo.com/install/">Install guide</a> ·
  <a href="#bug-reports-and-feature-requests">Report a bug</a> ·
  <a href="./README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="docs/images/hero.webp" width="880" alt="Changing a Grasshopper slider updates the Rhino view shown on the canvas">
</p>

> This repository does not host source code. It is the public hub for distribution details, bug reports, and feature requests.

## What it does

### Check your model without leaving the canvas

See your Rhino model update right beside your Grasshopper definition as you change parameters. No Yotsumeuo component is added to your definition. (Below, the Rhino window is shown on the left for comparison.)

<p><img src="docs/images/live-view.webp" width="760" alt="Left: the Rhino window. Right: the Yotsumeuo preview on the Grasshopper canvas showing the same model"></p>

### Select and edit with Gumball

Turn on Navigate to orbit, pan, zoom, and select Rhino objects inside the preview. With Rhino's Gumball enabled, edit them with Gumball. Grasshopper preview geometry that is not baked cannot be selected or edited.

<p><img src="docs/images/gumball.webp" width="560" alt="Editing a Rhino object with Gumball inside the preview"></p>

### Switch views and display modes

Choose a Rhino viewport (or Active viewport) from View, and switch display modes from Display mode, such as Wireframe, Shaded, Rendered, and Ghosted.

<p><img src="docs/images/display-modes.webp" width="760" alt="The display mode menu next to the preview"></p>

### Export images

Export the preview or the canvas, check the result in Output preview, and choose a format and size before saving.

<p><img src="docs/images/export.webp" width="560" alt="The Export window with Output preview"></p>

### Place it where you like

Move and resize the preview frame, and dock the toolbar to a canvas corner or along the preview edges.

<p><img src="docs/images/layout-dock.webp" width="760" alt="The toolbar docked at the top right corner of the canvas"></p>

<details>
<summary><b>All features in detail</b></summary>

- **Live Rhino view on the canvas**: Watch geometry update on the same canvas while adjusting Grasshopper parameters.
- **Flexible layout and docking**: Move and resize the preview frame, and dock the toolbar (vertical or horizontal) to the four canvas corners or at marked positions along the preview edges.
- **Navigation and editing**: Turn on Navigate to orbit, pan, zoom, and select Rhino objects inside the preview; with Rhino's Gumball enabled, edit them with Gumball. Grasshopper preview geometry that is not baked cannot be selected or edited.
- **Views and display modes**: Choose a Rhino viewport (or Active viewport) from View, and switch Rhino display modes such as Wireframe, Shaded, Rendered, and Ghosted.
- **Image export**: Export either Preview or Canvas (`Visible canvas`, `All objects`, or `Selected area`), check the result in Output preview before saving, and choose a format and dimensions (`Unit`: `px` or `mm`; available options depend on the format, and `mm` is not available for WebP). For `Selected area`, select components on the canvas before you open `Export image…`; it captures their bounding rectangle and can include nearby unselected components. Drag the width or height icon, or a label such as `DPI`, sideways to change a number field's value. Save the settings you use often as presets, then rename, delete, or drag them into a new order.
- **Settings**: Configure Display (`Background`, `Viewport guides`, `Axes size`, `Preview opacity`, `Frame rate limit`), Layout (`Preview layer` (`Front` / `Back`), `Position`, `Startup layout`), and Shortcuts (assign a shortcut or key combo to each action, or revert to the saved keys; `Keep typing in Grasshopper`, on by default, keeps letter and number keys typed on the GH canvas from reaching Rhino's command line). The `Theme` button to the left of the pin in Settings switches between light and dark. When the look matches the canvas again, it follows the canvas automatically.
- **Get started**: On first launch, the Get started checklist opens and walks you through the hard-to-find right-click actions (the preview grip, the frame edges, and the toolbar), each with a **Show me** demonstration. Reopen it any time from `Yotsumeuo → Get started`.

</details>

## Requirements

- **Runs on**: Grasshopper 1 in Rhino 7 (SR38 or later), Rhino 8 (SR38 or later) or Rhino 9 for Windows (x64). In Rhino 7, the preview can be slower than in Rhino 8 with heavy models.
- **Not available for**: Rhino for macOS, or Rhino 7 or 8 earlier than SR38 (on Windows, x64 only)
- **UI language**: Menus and settings in the plug-in are in English.
- **Grasshopper 2**: Planned for a later release. There is no release date yet.
- **Version and price**: Version 1.0.2, free (obtain any required Rhino license separately; commercial use allowed; the source is not public)

## How to install

Install from the Rhino Package Manager:

1. Save your work. If you use Rhino 7 or 8, update it to SR38 or later.
2. In the version of Rhino you want to use, type `_PackageManager` in the command line. Package Manager picks the right build for your Rhino.
3. Search for `Yotsumeuo`, verify the author (`Motoharu KATAOKA`) and version, and click `Install`.
4. Restart Rhino after installing.
5. Open Grasshopper 1 and check that one `Yotsumeuo` menu and one toolbar appear and the preview shows on the canvas. Unless you saved a layout, Navigate is on at every launch and the preview sits in front of Grasshopper components (`Front`).

For first steps, see the Installation page ([https://yotsumeuo.com/install/](https://yotsumeuo.com/install/)) or `QUICK_START_EN.txt`, which is included in the installed plug-in package. Yotsumeuo is also listed on Food4Rhino: [https://www.food4rhino.com/en/app/yotsumeuo](https://www.food4rhino.com/en/app/yotsumeuo).

## How to uninstall

Save your work, open `_PackageManager`, select Yotsumeuo on the `Installed` tab, click `Uninstall`, and restart Rhino. Your saved settings (`%APPDATA%\Yotsumeuo`) and the WebP encoder cache (`%LOCALAPPDATA%\Yotsumeuo`) stay on the PC. To remove them, close Rhino and delete both folders.

## Known issues

See the Known issues section of [CHANGELOG.md](CHANGELOG.md).

## Bug reports and feature requests

Yotsumeuo never sends information over the network without your action.

### 1. From the Grasshopper menu bar (recommended)

For bug reports and anything that needs environment details, choose `Yotsumeuo → Feedback / report a bug…` in the Grasshopper menu bar.

- It fills in your Yotsumeuo, Rhino, and Windows versions and basic display and GPU information (feature requests posted publicly on GitHub include only the version lines). **Show all** shows the full report before you send it.
- Choose email (private: open a Gmail draft in your browser, or use your email app) or a GitHub issue (public). Either way it only opens a draft, so you decide whether to send it. A GitHub draft or a Gmail draft in your browser carries the title and report text in the link, so they reach GitHub or Google when the page opens; a GitHub issue becomes public only when you submit it. If the report is too long for the link, a Gmail draft or your email app gets only the beginning of the report and a GitHub draft gets only the title; the full report is always copied to the clipboard, so you can paste it over the shortened email text or into the GitHub issue. See [PRIVACY.md](./PRIVACY.md) for details.
- It does not add your model, file paths, Windows username, or email address. The name you type (optional) goes into email reports only; GitHub issues appear under your GitHub username.
- If a log would help, save it with **Save log…** in the report preview (**Show all**) and attach it yourself. Logs are never sent automatically.

### 2. GitHub Issues (public)

For public bug reports and feature requests, open an issue in this repository: [New issue](https://github.com/Motoharu-Kataoka/Yotsumeuo/issues/new/choose) (requires a GitHub account).

- Everything posted in Issues is public.
- Do not attach confidential models, personal or organizational confidential information, or full file paths.

### 3. Email (private inquiries or if you cannot open Rhino)

For private inquiries, or if Yotsumeuo will not install or Rhino will not start, email [kataokamotoharu@gmail.com](mailto:kataokamotoharu@gmail.com).

## Terms of use (summary)

This summary is governed by the included `LICENSE.txt`. See the included `LICENSE.txt` and the Terms of use page ([https://yotsumeuo.com/terms/](https://yotsumeuo.com/terms/)) for the binding full terms.

- Yotsumeuo is free to use for personal, educational, business, and commercial work. You must obtain any required license for Rhino and other host products separately.
- Except where applicable law permits otherwise, selling or redistribution is prohibited. Deploying Yotsumeuo on devices within your own organization for work or education is not redistribution.
- Source code is not publicly released (not open source).
- Yotsumeuo is provided as is without warranty to the extent permitted by applicable law. Keep backups of important models and settings.

## Author and trademarks

- Author: Motoharu KATAOKA
- Rhino and Grasshopper are registered trademarks of Robert McNeel & Associates. Yotsumeuo is not affiliated with or endorsed by Robert McNeel & Associates.
