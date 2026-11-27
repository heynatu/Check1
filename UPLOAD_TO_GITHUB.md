# Upload TinHocVui completely to GitHub

The application files must all be committed to the same Git repository. Vercel builds the Git commit, not the ZIP on your computer.

## Recommended Windows PowerShell workflow

1. Extract the package and open a PowerShell terminal in the **TinHocVui** folder, the one containing `package.json`.
2. Run `node scripts/check-source.mjs` (requires Node 24 for other build steps; source check works with recent Node versions).
3. Clone the repository you actually linked to Vercel into a DIFFERENT folder (example below).
4. Copy all files including hidden `.github` from the extracted project to the clone. Keep `.git` in the clone unchanged.
5. Stage, verify, commit, and push. Verify the commit has `src/main.tsx` and `scripts/check-source.mjs`.

Example (starting in extracted TinHocVui folder):

```powershell
$Source = (Get-Location).Path
$Clone = Join-Path (Split-Path $Source -Parent) 'Check1-upload'
git clone https://github.com/heynatu/Check1.git $Clone
Get-ChildItem -LiteralPath $Source -Force | Where-Object { $_.Name -notin @('.git','node_modules','dist') } | Copy-Item -Destination $Clone -Recurse -Force
Set-Location $Clone
git add -A
git ls-files --error-unmatch src/main.tsx src/App.tsx scripts/check-source.mjs package.json package-lock.json
node scripts/check-source.mjs
git status
git commit -m 'Upload complete TinHocVui website'
git push origin main
```

Note: when the destination has an old file with the same name, it will be replaced. Review `git status` before committing. Copying does not delete files that only exist in the old repository, so review any obsolete files.

After the push, visit the GitHub `Check1` repository and verify the `src` and `scripts` folders exist, including the actual files, in the latest commit on `main`. In Vercel, configure Root Directory to the folder containing `package.json`, normally `./`. Redeploy latest `main` commit.

Do not upload the ZIP itself as the only file in GitHub: GitHub/Vercel will not automatically unpack it.
