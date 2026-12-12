# Yotsumeuo

A free plug-in that shows a live Rhino view on the Grasshopper canvas. Check your model, move the view, select Rhino objects and edit them with Gumball, and export images without adding a dedicated Grasshopper component.

- Website: [https://yotsumeuo.com](https://yotsumeuo.com)
- 日本語：[README.ja.md](./README.ja.md)

> This repository does not host source code. It is the public hub for distribution details, bug reports, and feature requests.

### What it does

- **Live Rhino view on the canvas**: Watch geometry update on the same canvas while adjusting Grasshopper parameters.
- **Flexible layout and docking**: Move and resize the preview frame, and dock the toolbar (vertical or horizontal) to the four canvas corners or at marked positions along the preview edges.
- **Navigation and editing**: Turn on Navigate to orbit, pan, zoom, and select Rhino objects inside the preview; with Rhino's Gumball enabled, edit them with Gumball. Grasshopper preview geometry that is not baked cannot be selected or edited.
- **Views and display modes**: Choose a Rhino viewport (or Active viewport) from View, and switch Rhino display modes such as Wireframe, Shaded, Rendered, and Ghosted.
- **Image export**: Export either Preview or Canvas (`Visible canvas`, `All objects`, or `Selected area`), check the result in Output preview before saving, and choose a format and dimensions (`Unit`: `px` or `mm`; available options depend on the format, and `mm` is not available for WebP). For `Selected area`, select components on the canvas before you open `Export image…`; it captures their bounding rectangle and can include nearby unselected components. Drag the width or height icon, or a label such as `DPI`, sideways to change a number field's value. Save the settings you use often as presets, then rename, delete, or drag them into a new order.
- **Settings**: Configure Display (`Background`, `Viewport guides`, `Axes size`, `Preview opacity`, `Frame rate limit`), Layout (`Preview layer` (`Front` / `Back`), `Position`, `Startup layout`), and Shortcuts (assign a shortcut or key combo to each action, or revert to the saved keys; `Keep typing in Grasshopper`, on by default, keeps letter and number keys typed on the GH canvas from reaching Rhino's command line). The button at the top right of Settings switches the theme (follow the canvas, `Light`, or `Dark`).
- **Get started**: On first launch, the Get started checklist opens and walks you through the hard-to-find right-click actions (the preview grip, the frame edges, and the toolbar), each with a **Show me** demonstration. Reopen it any time from `Yotsumeuo → Get started`.

### Requirements

- **Runs on**: Rhino 8 SR38 or later for Windows (x64)
- **Not available for**: Rhino for macOS, Rhino 7, and Rhino 8 earlier than SR38 (Windows x64 only)
- **Planned**: Support for Grasshopper 2 in Rhino 9 is under consideration. No date yet.
- **Version and price**: Version 1.0.0, free (obtain any required Rhino license separately; commercial use allowed; closed source)

### How to install

Install from the Rhino Package Manager:

1. Update Rhino 8 to SR38 or later (on an earlier Rhino 8, Package Manager may not find Yotsumeuo), and save your work.
2. Type `_PackageManager` in the Rhino command line.
3. Search for `Yotsumeuo`, verify the author (`Motoharu KATAOKA`) and version, and click `Install`.
4. Restart Rhino after installing.
5. Open Grasshopper and check that one `Yotsumeuo` menu and one toolbar appear and the preview shows on the canvas. Unless you saved a layout, Navigate is on at every launch and the preview sits in front of Grasshopper components (`Front`).

For first steps, see the Installation page ([https://yotsumeuo.com/install/](https://yotsumeuo.com/install/)) or the included `QUICK_START_EN.txt`. Yotsumeuo will also be listed on Food4Rhino.

### How to uninstall

Save your work, open `_PackageManager`, select `yotsumeuo` on the `Installed` tab, click `Uninstall`, and restart Rhino. Your saved settings (`%APPDATA%\Yotsumeuo`) and the WebP encoder cache (`%LOCALAPPDATA%\Yotsumeuo`) stay on the PC. To remove them, close Rhino and delete both folders.

### Known issues

See the Known issues section of [CHANGELOG.md](CHANGELOG.md).

### Bug reports and feature requests

Yotsumeuo never sends information over the network without your action.

#### 1. From the Grasshopper menu bar (recommended)

For bug reports and anything that needs environment details, choose `Yotsumeuo → Feedback / report a bug…` in the Grasshopper menu bar. It fills in your Yotsumeuo, Rhino, and Windows versions and basic display and GPU information (feature requests posted publicly on GitHub include only the version lines), and **Show all** shows the full report before you send it. Choose email (private: open a Gmail draft in your browser, or use your email app) or a GitHub issue (public). Either way it only opens a draft, so you decide whether to send it. It does not include your model, file paths, user name, or email address. A GitHub draft or a Gmail draft in your browser carries its title and text in the link, so they reach GitHub or Google when the page opens; a GitHub issue becomes public only when you submit it. See [PRIVACY.md](./PRIVACY.md) for details. If a log would help, save it with **Save log…** in the report preview (**Show all**) and attach it yourself; logs are never sent automatically.

#### 2. GitHub Issues (public)

For public bug reports and feature requests, open an issue in this repository: [New issue](https://github.com/Motoharu-Kataoka/Yotsumeuo/issues/new/choose) (requires a GitHub account).

- Everything posted in Issues is public.
- Do not attach confidential models, personal details, or private file paths.

#### 3. Email (private inquiries or if you cannot open Rhino)

For private inquiries, or if Yotsumeuo will not install or Rhino will not start, email [kataokamotoharu@gmail.com](mailto:kataokamotoharu@gmail.com).

### Terms of use (summary)

This summary is governed by the included `LICENSE.txt`. See the included `LICENSE.txt` and the Terms of use page ([https://yotsumeuo.com/terms/](https://yotsumeuo.com/terms/)) for the binding full terms.

- Yotsumeuo is free to use for personal, educational, business, and commercial work. You must obtain any required license for Rhino and other host products separately.
- Except where applicable law permits otherwise, selling or redistribution is prohibited. Deploying Yotsumeuo on devices within your own organization for work or education is not redistribution.
- Source code is not publicly released (not open source).
- Yotsumeuo is provided as is without warranty to the extent permitted by applicable law. Keep backups of important models and settings.

### Author and trademarks

- Author: Motoharu KATAOKA
- Rhino and Grasshopper are registered trademarks of Robert McNeel & Associates. Yotsumeuo is not affiliated with or endorsed by Robert McNeel & Associates.
