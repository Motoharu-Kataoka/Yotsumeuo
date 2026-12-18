# Release notes

## 1.0.2 - 2026-12-18

### Rhino 7 and Rhino 9
- You can now use Yotsumeuo with Grasshopper 1 in Rhino 7 (SR38 or later) and Rhino 9 on Windows x64. Rhino 8 still needs SR38 or later.
- This release does not include Grasshopper 2.

### Changes
- In Get started, you can move the preview during Show me. The guide hides while you drag and reappears at the new location when you release the mouse.
- In Rhino 9, dark edges could look too light on a transparent background when output gamma was above 1. They now stay closer to their original color.

### Known issues
- On heavy models in Rhino 8, the screen can take about 0.05–0.1 seconds to update after you drag and release the toolbar.
- In Rhino 7, the preview can be slower than in Rhino 8 with heavy models.
- In Rhino 7, Gumball in the preview works only with objects in model space.

## 1.0.1 - 2026-12-14

### Fixes
- Pressing Ctrl+Z once now undoes a paste in a name field, even when the text mixes English and Japanese.
- The Feedback window now shows the Windows version once (for example, “Windows 11” instead of “Windows Windows 11”).

### Known issues
- The known issues listed under 1.0.0 still apply.

## 1.0.0 - 2026-12-12

### Changes
- First public release.
- Shows a live Rhino view on the Grasshopper canvas, with no component added to your definition.
- Navigate in the preview (orbit, pan, zoom), select Rhino objects with a click or a window/crossing drag, and edit them with Rhino's Gumball.
- Switch the Rhino view and display mode from the toolbar.
- Move and resize the preview; dock the toolbar at the canvas corners or along the preview's edges.
- Export the preview or the canvas as an image, with an output preview, size presets you can save and reorder, and number fields you can change by dragging their labels.
- Settings for theme, background, viewport guides, opacity, frame rate limit, layout, and keyboard shortcuts.
- A Get started checklist on first launch, and a Feedback window that opens a draft by email or as a GitHub issue.

### Requirements
Rhino 8 SR38 or later for Windows (x64).

### Known issues
- Yotsumeuo is built for Rhino 8 SR38 (8.38.26342). On an earlier Rhino 8 build, it may not load. Update Rhino to the latest service release.
- On a heavy document, the screen can take about 0.05–0.1 s to update after you drag the toolbar and release it.

### Upgrade notes
None.
