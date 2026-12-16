# What Yotsumeuo does and doesn't do

## What it does

Yotsumeuo shows a Rhino view on the Grasshopper canvas. Inside that preview you can check your model, move the view, select Rhino objects, switch display modes, and export the preview or the canvas as an image.

## What it doesn't do

- Yotsumeuo has no network code of its own. Updates come through the Rhino Package Manager.
- It does not collect your models, file paths, document names, user name, or PC name.
- It opens your browser or email app only when you choose to: **Yotsumeuo website** in the menu, or a draft from the Feedback window.

## What it stores on your PC

- Settings and layout: `%APPDATA%\Yotsumeuo\preferences.xml`
- The WebP encoder included in Yotsumeuo, saved from the plug-in on your first WebP export: `%LOCALAPPDATA%\Yotsumeuo\bin\<sha256>\cwebp.exe` (checked against its SHA-256 before use)

## Sending feedback is always your choice

Nothing is sent without your action.

1. Choose `Yotsumeuo → Feedback / report a bug…` in the Grasshopper menu bar. **Show all** shows the full report before you do anything with it.
2. Choose how to send: email (private — a Gmail draft in your browser, or your email app) or a GitHub issue (public).
3. The window only opens a draft. You decide whether to send the email or submit the issue.

When you open a GitHub draft or a Gmail draft in your browser, the title and report text are placed in the link, so they reach GitHub or Google as soon as the page opens, before you submit or send. A GitHub issue becomes public only after you submit it. If the report is too long for the link, a Gmail draft or your email app gets only the beginning of the report and a GitHub draft gets only the title; the full report is always copied to the clipboard, so you can paste it over the shortened email text or into the GitHub issue.

What a report contains:

| Report | Environment details included |
| --- | --- |
| Feature request on GitHub (public) | Yotsumeuo version and build ID, Rhino version, Windows version. |
| Bug report, and anything sent by email | The items above, plus details that help with display problems: .NET runtime, graphics card, displays and scaling, canvas DPI, Rhino's language, and the preview's settings at the time of the report (display mode, view, sizes, background, toolbar layout, number of assigned shortcuts). |

Never included: your models, file paths, document names, user name, PC name, or the list of your other plug-ins. If you type your name for a reply, it goes only into an email report, never into a GitHub report.

Logs are never sent automatically. If a log would help, save it with **Save log…** in the report preview and attach it yourself.

## Included third-party software

Yotsumeuo includes `cwebp` from libwebp (for WebP export) and the Geist and Lato fonts. Their licenses are in `THIRD_PARTY_NOTICES.txt`, `OFL-Geist.txt`, and `OFL-Lato.txt` in the package.

## Who makes it

Motoharu KATAOKA · https://yotsumeuo.com

## How to remove it

Save your work, open Rhino's `_PackageManager`, select `yotsumeuo` on the Installed tab, click **Uninstall**, and restart Rhino.

Uninstalling keeps your settings. To remove everything, close Rhino and delete `%APPDATA%\Yotsumeuo` and `%LOCALAPPDATA%\Yotsumeuo`.
