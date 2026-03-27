# Machine & Equipment AuditSync

An offline-capable inventory audit tool for machines and equipment.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The full application |
| `_config.yml` | GitHub Pages configuration |
| `.nojekyll` | Prevents Jekyll from interfering |
| `README.md` | This file |

## Deploy to GitHub Pages

1. Upload all files to your GitHub repository (including hidden files like `.nojekyll`)
2. Go to **Settings → Pages**
3. Set source to **main** branch, **/ (root)** folder
4. Click **Save**
5. Your app will be live at:
   `https://yourusername.github.io/your-repo-name/`

## Features
- QR code scanning and printing
- Team member tracking
- Works fully offline after first load
- Real-time sync via Supabase (optional)

## Optional: Enable Supabase Sync
Edit `index.html` and fill in your credentials:
```js
window.SUPABASE_URL = 'https://your-project.supabase.co';
window.SUPABASE_ANON_KEY = 'your-anon-key';
```
