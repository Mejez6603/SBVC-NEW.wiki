# Developer Guide

SBVC uses plain HTML, CSS and JavaScript. There is no framework, build step or Node.

Read [CONTRIBUTING.md](https://github.com/Mejez6603/SBVC-NEW/blob/main/CONTRIBUTING.md) for the full steps. This page is a short overview.

## Set up

```powershell
git clone https://github.com/Mejez6603/SBVC-NEW.git
```

Open the folder, double-click `START.bat`, then open <http://localhost:8765>.

## How it fits together

- The controller and Presentation windows communicate through the browser's `localStorage` and `storage` events.
- Scripts share functions through `window.SBVC`.
- Media files are kept in the browser's IndexedDB.
- The online site is hosted on Vercel.

| Folder or file | Contents |
| --- | --- |
| `*.html` | The pages; `present.html` is the projector window |
| `js/state.js` | Shared state, window messages and the font list |
| `js/preaching.js` | The Preaching and PowerPoint editor |
| `js/hymnals.js`, `js/player.js` | Hymns and media playback |
| `js/live.js` | Live mode, chat and its security checks |
| `js/lessons.js` | Online lessons |
| `js/backup.js` | Backup and restore |
| `js/pptx.js` | PowerPoint import and export |
| `js/vendor/` | Libraries stored in the project |
| `data/` | Bible text, hymns and book names |
| `firestore.rules` | Online lesson database rules |
| `vercel.json` | Security headers and clean web addresses |

## Branches

> **`main` is live.** The online site is published from it. Work on a separate branch and open a pull request.

## Code rules

- Match the style of the code around you.
- Put JavaScript in `js/` files. Don't use inline scripts or `onclick=` attributes. The online security policy blocks them, even though they work with `START.bat`.
- Don't load libraries or fonts from outside websites.
- Discuss new outside services first. Their addresses must be added to `vercel.json` and explained in `SECURITY.md`.
- Keep `.html` in links between pages so local use works.
- Treat imported files, Live messages and online lessons as untrusted. Check them before use.
- **Never commit real secrets** or private information, including passwords, private keys, service account keys, Gemini keys or personal email addresses. Public browser keys used by the site's services are explained in the [Site Owner Guide](Site-Owner-Guide).

## Test your change

There are no automatic tests in the project, so test by hand:

- [ ] The changed page works, with no browser console errors.
- [ ] The Presentation window shows the right content.
- [ ] After changing shared files, check all controller pages and About.
- [ ] Older saved slides and settings still open.
- [ ] For Live mode, test with a host and a helper.
- [ ] For `vercel.json` or a new connection, test on a Vercel preview or the online site. `START.bat` doesn't send the same security headers.

Back up your browser data before testing.

## Record your change

Add a row to [UPDATE_LOG.xlsx](https://github.com/Mejez6603/SBVC-NEW/blob/main/UPDATE_LOG.xlsx) (Excel), on the **Update Log** sheet: Version, Date, Time, Type, What changed, Files and your name. Its **How to Add** sheet has the full steps.

- **One version per day of work** (`vMAJOR.MINOR.PATCH`). A day with only fixes, text corrections or checks raises the last number; a day that adds something new raises the middle number. Add each new version to the **Versions** sheet.
- **Excel files can't be merged.** Pull first, close the file before you pull or push, and let only one person edit it at a time.

Types: `NEW`, `ADD`, `CHANGE`, `FIX`, `REMOVE`, `SECURITY`, `TEXT` (Bible or hymn text), `CHECK` (text checked), `NOTE`. Update the README, and this wiki, when a feature changes.

## Bible and hymn corrections

Compare the text with a trusted copy of the **same version**, and name that copy in your pull request. Save files as UTF-8, change only the text, and open the edited book or hymn to check it. Only add content you have the right to share.

## Project policies

[Code of Conduct](https://github.com/Mejez6603/SBVC-NEW/blob/main/CODE_OF_CONDUCT.md) · [Security Policy](https://github.com/Mejez6603/SBVC-NEW/blob/main/SECURITY.md) · [MIT License](https://github.com/Mejez6603/SBVC-NEW/blob/main/LICENSE)
