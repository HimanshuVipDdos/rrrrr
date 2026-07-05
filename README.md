# Rent Receipt Generator

Free, browser-only rent receipt generator for HRA exemption. Koi login/signup nahi — sab kuch client-side hota hai, kuch bhi server pe upload nahi hota.

## GitHub pe upload karne ke steps

⚠️ Zip extract karne ke baad seedha inhi files (`index.html`, `vercel.json` etc.) waali folder ke andar terminal kholo — koi aur naya folder mat banao aur na hi files ko kisi sub-folder mein daalo. `index.html` GitHub repo ke root mein hi dikhna chahiye (kisi folder ke andar nahi), warna Vercel usse dhoondh nahi payega aur 404 aayega.

Terminal (Mac/Linux) ya Git Bash (Windows) mein is folder ke andar ye commands chalao:

```bash
git init
git add .
git commit -m "Initial commit - rent receipt generator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(Pehle GitHub.com pe jaake naya empty repo bana lo — bina README/license ke — phir uska URL upar `<your-username>/<repo-name>` mein daal do.)

## Vercel pe deploy karne ke steps

1. https://vercel.com pe login karo (GitHub account se)
2. "Add New" → "Project" click karo
3. Apna GitHub repo import karo
4. Framework Preset: **Other** select karo (koi build command nahi chahiye)
5. "Deploy" dabao — 30 second mein live link mil jayega

Har baar jab tum GitHub pe naya commit push karoge, Vercel automatically redeploy kar dega.

## Files

- `index.html` — pura tool (HTML + CSS + JS ek hi file mein)
- `vercel.json` — clean URLs ke liye minimal config
- `.gitignore` — unnecessary files ko git se bahar rakhta hai
