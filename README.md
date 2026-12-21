# Surf Cams Carolinas and Virginia

A single-page directory of live surf cams from Virginia Beach down to Charleston, SC.

Cameras are linked, not copied. Edit the `SPOTS` array at the top of the script in `index.html` to add, fix or reorder spots.

## Deploy to GitHub Pages (PowerShell)

```powershell
cd surf-cams
git init -b main
git add .
git commit -m "Initial surf cams page"
gh repo create surf-cams --public --source . --push
gh api -X POST repos/:owner/surf-cams/pages -f "source[branch]=main" -f "source[path]=/"
```

The site will be live in a minute or two at `https://<your-username>.github.io/surf-cams/`.
