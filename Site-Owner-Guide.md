# Site Owner Guide

For the person who looks after the online site and its services. The [README](https://github.com/Mejez6603/SBVC-NEW#online-site) has more detail.

## Hosting

Vercel publishes the site from the GitHub repository when changes are pushed to `main`.

If the web address changes, update:

- the link preview tags in the pages
- `sitemap.xml` and `robots.txt`
- any service settings that list the old address

## Online lesson database

Online lessons use Firebase **Cloud Firestore**. The project ID and web API key are in `js/lessons.js`.

### Publish the rules

1. Open the project in the [Firebase console](https://console.firebase.google.com).
2. Go to **Firestore Database → Rules**.
3. Replace the rules with the contents of [`firestore.rules`](https://github.com/Mejez6603/SBVC-NEW/blob/main/firestore.rules).
4. Click **Publish**.

Do this again whenever the file changes. **Publishing the website doesn't update the database rules.**

### Remove a lesson

Only someone with console access can do this. Check the lesson ID carefully, because deletion may not be reversible. Delete:

- the lesson's entries under `history`
- its document in `lessons`
- its document in `lessonKeys`

Its pictures are stored separately in `lessonImages`, and other lessons may use the same pictures.

### Reset a lost edit code

First make sure the request comes from someone allowed to edit the lesson.

1. Make a new code of 12 capital letters and numbers.
2. Calculate its SHA-256 fingerprint without dashes, in small letters.
3. In `lessonKeys`, set that lesson's `hash` to the fingerprint.
4. Give the new code privately to the editor.

### Spam and limits

People don't need to sign in to add lessons, so spam or unwanted content is possible, and it can use up the free daily limits. Check the lesson list from time to time. **Firebase App Check** or sign-in could reduce this risk, but neither is set up.

## Keys visible in the site

Some services need a key in the browser's code, where anyone can read it.

| Service | What to know |
| --- | --- |
| Firebase web API key | Public by design. The **Firestore rules**, not the key, protect the lessons. |
| Metered TURN credential API key | Someone who copies it could use up the relay allowance. Replace the credential if misused. |
| Web3Forms access key | Someone who copies it could send unwanted messages. |

**Never put these in the site:** a Gemini key, a Firebase service account key, the Metered secret key or any password. Encoding or encrypting a secret inside the website's code doesn't protect it.

### Firebase key restrictions

In [Google Cloud Credentials](https://console.cloud.google.com/apis/credentials), select the Firebase project and open its web key.

- **API restrictions:** allow only what the app needs. Cloud Firestore is required. Don't allow **Generative Language API**. SBVC doesn't need **Firebase AI Logic API**. If you add another Firebase feature, allow the APIs it needs.
- **Website restrictions:** list the site's address. In testing on 2026-11-30, a Google sign-in service enforced this limit, but Firestore web requests didn't. **Don't rely on it to protect the database.**

GitHub secret scanning may flag this key. Confirm it is the Firebase web key and that its restrictions and database rules are correct before closing the alert. Handle any real secret differently: revoke or replace it right away.

## Live mode relay

The relay settings are in `RELAY` near the top of `js/live.js`. The account's address must also be allowed in `vercel.json`.

- Check usage and renewal in the Metered dashboard. The README records the plan as a **500 MB trial**.
- Use a TURN credential's **API key**, never the account's secret key.
- To test, open **Local / Live → Test connection**.

## Report / Message form

The form uses Web3Forms. Its access key is in `data-access-key` in `about.html`. To send messages somewhere else, create a new key in Web3Forms and replace it. This avoids putting an email address in the site.

## Wiki editing

In the repository's **Settings → General → Features**, keep **Restrict editing to collaborators only** turned on.
