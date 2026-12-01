# kodui · Free Sample — Thai-ready CSS buttons and login form

Production-ready buttons and a login form. Thai-ready, responsive, dark and light themes.
Plain HTML + CSS + JavaScript, no dependencies.

## What's inside

| Component | Folder | Highlights |
| --- | --- | --- |
| 01 Aurora Button | `components/01-aurora-button/` | Spinning gradient border, glow on hover (pure CSS) |
| 02 Action Button | `components/02-action-button/` | Click ripple + loading and success states |
| 03 Glass Login | `components/03-glass-login/` | Frosted glass, floating labels, show/hide password, Thai validation messages |

Open `index.html` to see all three together.

## Usage

1. Copy the component's folder into your project.
2. Add `<link rel="stylesheet" href="style.css">` to `<head>`.
3. Copy the markup from `index.html` into your page.
4. If the component has a `script.js`, add `<script src="script.js"></script>` before `</body>`.

Recommended font: IBM Plex Sans Thai from Google Fonts (already linked in each `index.html`).
Without it, the components fall back to Noto Sans Thai or the system font.

## Customize

Every component uses CSS variables, so you can recolor it without editing the CSS file.

```html
<button class="ui-aurora" style="--ui-a1:#facc15; --ui-a2:#fb7185; --ui-a3:#f97316">Sign up</button>
```

| Component | Main variables |
| --- | --- |
| Aurora Button | `--ui-a1` `--ui-a2` `--ui-a3` `--ui-surface` `--ui-text` |
| Action Button | `--ui-from` `--ui-to` `--ui-ok` |
| Glass Login | `--ui-accent` `--ui-glass` `--ui-error`, background `--ui-blob-1..3` |

**Dark/light** follows the system setting, or force it with `<html data-theme="dark">` / `<html data-theme="light">`.

**Connect to your backend**
- Action Button: replace `fakeRequest()` in `script.js` with a `fetch` to your API.
- Glass Login: add `fetch('/api/login', …)` where `script.js` says "ตัวอย่าง" (example).
- ASP.NET Razor: the markup works as is; add `asp-for` and `@Html.AntiForgeryToken()` to the form.

## Browser support

Current Chrome, Edge, Safari and Firefox.
The glass effect uses `backdrop-filter`; older browsers show a plain translucent card.
Users with "reduce motion" enabled get fewer animations automatically.

## License

Free for personal and client projects, unlimited projects.
Do not resell or redistribute it as a UI kit or as source files. See `LICENSE.txt`.

---
kodui · https://kodui-th.github.io · [Store link] · [LINE OA]
