# Smart Scratch — public docs site

This directory is the source for the public-facing privacy policy hosted on
GitHub Pages. The Play Console requires a public HTTPS URL for the policy.

## One-time setup

1. On GitHub.com, sign into the `smart-scratch` organisation.
2. Create a new **public** repository named exactly `smart-scratch.github.io`
   (the org-wide Pages domain). Leave it empty — no README, no .gitignore.
3. From this directory, push:

   ```powershell
   cd D:\projects\texas_lottery\docs\privacy-site
   git init
   git add .
   git commit -m "Smart Scratch privacy policy v1"
   git branch -M main
   git remote add origin https://github.com/smart-scratch/smart-scratch.github.io.git
   git push -u origin main
   ```

4. On GitHub: **Settings → Pages**. Confirm:
   - Source: **Deploy from a branch**
   - Branch: `main` / `(root)`
   - Save.

5. Wait ~1 minute for the first deploy. Your public URL will be:
   **https://smart-scratch.github.io/**

   That root URL serves `index.md` (the privacy policy). Paste it into
   Play Console → App content → Privacy Policy.

## Updating the policy

After the initial deploy:

```powershell
cd D:\projects\texas_lottery\docs\privacy-site
# edit index.md ...
git add index.md
git commit -m "Update privacy policy: <what changed>"
git push
```

Changes are live within a minute.

Also update the `Last updated` date at the top of `index.md` when you make
material changes. If the change is significant, bump `VERSION` in
`app/src/main/java/com/smartscratch/texas/ui/DisclaimerDialog.kt` so every
existing user is re-prompted to accept on next launch.
