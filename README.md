# THYNK IPA — GitHub + Render + Supabase

A responsive, screenshot-inspired dark IPA library. There are **no sample apps**. Visitors select their own `.ipa` file using the iPad Files picker, upload it, and after a successful upload it appears in the public list immediately. An optional PNG/JPG/WebP icon can be added.

## Files
- `index.html` — complete frontend and upload form
- `supabase.sql` — database table and public upload/download policies

## A. Create the storage/database backend
1. Go to https://supabase.com in Safari and create a project.
2. Wait until the project is ready.
3. In **Storage**, create a bucket named exactly `ipa-files`. Set it to **Public**.
4. Open **SQL Editor**, create a new query, paste all of `supabase.sql`, and run it.
5. Open **Project Settings → API** (or API Keys). Copy the **Project URL** and the **anon / publishable public key**.
6. In `index.html`, replace:
   - `PASTE_SUPABASE_PROJECT_URL_HERE`
   - `PASTE_SUPABASE_ANON_KEY_HERE`
   with those two values.
7. Save `index.html`.

Never put a `service_role`, secret, or private key in the HTML. The anon/publishable key is designed for browser use; the SQL policies define what it can do.

## B. Upload files to GitHub from iPad
1. Open https://github.com in Safari and sign in.
2. Create a new repository named `thynk-ipa` (Public is easiest for this static site).
3. Open the repository. Choose **Add file → Upload files**.
4. Upload `index.html` and `supabase.sql`. You can also upload this README.
5. Tap **Commit changes**.

If iPad's file picker shows the extracted folder, open it and select the files inside. You do not need to upload the ZIP itself.

## C. Deploy on Render
1. Open https://render.com in Safari and sign in with GitHub.
2. Choose **New → Static Site**.
3. Connect the `thynk-ipa` repository.
4. Branch: `main`.
5. Build command: leave blank.
6. Publish directory: `.`
7. Choose **Create Static Site**. Open the generated `https://....onrender.com` address.

## D. Upload from iPad
1. Open your deployed website in Safari.
2. Scroll to **UPLOAD YOUR IPA**.
3. Tap the file chooser and select an `.ipa` from **Files → On My iPad** or **iCloud Drive**.
4. Enter an app name; version and description are optional.
5. Optionally choose an app icon image.
6. Tap **UPLOAD IPA FILE** and keep Safari open until the success message appears. It should then show in the library.

## Important security and operating notes
- **Instant public uploads are enabled by design.** Anyone can upload and anyone can download. The SQL policies deliberately permit anonymous uploads; do not use this configuration for private files.
- Public anonymous upload endpoints can be abused (spam, illegal files, storage-cost attacks). Before sharing the site broadly, add CAPTCHA/Turnstile, rate limiting, moderation/removal tools, server-side file validation, malware scanning, and storage quotas. Consider requiring sign-in or approval for a safer public service.
- The HTML checks the `.ipa` extension and applies a 500 MB front-end limit, but browser checks can be bypassed. Enforce real limits at the storage/backend level too. Supabase project and bucket limits apply.
- This starter stores public download URLs. Anyone who has a URL can access the file.
- Only upload apps/files you own or are authorized to distribute. Respect copyright and app developers' terms.
- An IPA download is not automatically installable. A valid Apple-supported signing and distribution method is still required. This site does not sign apps or bypass iOS security.
- The app icon is optional and is stored as an image in the same bucket under `icons/`.
