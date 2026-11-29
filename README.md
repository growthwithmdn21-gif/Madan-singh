# खेती बुद्धि — Study Planner (B.Sc. Agriculture, BAYTU)

Madan Singh Bhati ke liye banaya gaya personal study dashboard.

## Kaise chalayein
- `index.html` file ko browser (Chrome/Edge) mein khol dein — bas. Koi install nahi, internet nahi chahiye.
- Ya poora folder ZIP karke pen-drive mein le jaayein aur wahan se `index.html` khol lein.

## Files
- `index.html` — page structure
- `styles.css` — design + light/dark theme
- `app.js` — saara data, charts aur logic

## Kya kya hai
- 5 KPI cards (trend ke saath)
- 5 charts: weekly bar + goal line, subject donut, day-discipline ring, subject progress bars, season panel
- Sortable + filterable table (search, subject, type, status)
- Date range (pichla / is / agla hafta) aur segment filter (सब / पढ़ाई / कॉलेज / स्वयं)
- Weekly planner — task ko click karke complete karo
- Focus timer (25 min pomodoro)
- Dark mode toggle
- Mobile par responsive
- Aapke jo tasks add karoge wo browser mein save rehte hain (reload ke baad bhi)

## Note
Saara data sample hai — ye sirf aapke liye banayi hui demo hai.
Apna asli data daalna ho to `app.js` ke `buildData()` function mein badal dein.

## Mobile ki home screen par app ki tarah lagana
1. Ye poora folder free mein online daalo (GitHub Pages ya Netlify), taaki ek link mil jaaye.
2. Phone mein **Chrome** se wo link kholo.
3. ⋮ menu dabao, phir **"Add to Home screen" / "Install app"** chuno.
4. Home screen par 🌱 **Kheti Buddhi** ka icon aa jayega. Ek baar khulne ke baad ye bina internet ke bhi chalega.

Note: `manifest.webmanifest`, `sw.js` aur icons ki wajah se ye app ki tarah install ho paata hai. Inko delete mat karna.
