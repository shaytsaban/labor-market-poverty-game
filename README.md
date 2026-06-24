# 🎮 שוק העבודה ועוני — Arcade Edition

משחק לימוד אינטראקטיבי בסגנון **ארקייד רטרו** (RTL, עברית) שמבוסס על **שיעור 12 – כמה מילים על שוק העבודה ועל עוני**.
התלמיד/ה מזין/ה שם + אימייל, עובר/ת 6 שלבים עם הסברים מפורטים, עונה על 22 שאלות, אוסף/ת XP וחיים, ובסוף מקבל/ת **תעודת סיום** להורדה — עם המון קונפטי בדרך. 🎉

> An interactive, retro-arcade study game (Hebrew, right-to-left) covering an economics lesson on the **labor market** and **poverty**. Sign in, clear 6 stages, answer 22 questions with richly explained solutions, earn XP, and download a completion certificate.

---

## ✨ מה יש בפנים

- **מסך כניסה** — שם + אימייל (עם ולידציה), בסגנון "PRESS START".
- **מפת שלבים** — 6 עולמות שנפתחים בהדרגה, כולל שלבי **BOSS**.
- **מסכי לימוד** — הסברים נקיים ומפורטים: הגדרות, נוסחאות, דוגמאות פתורות צעד-צעד, וטבלאות.
- **שאלות אינטראקטיביות** — לוחצים על תשובה, מקבלים משוב מיידי, **הסבר מפורט במיוחד**, וניתוח של כל מסיח בנפרד.
- **גיימיפיקציה** — ניקוד, פס XP, רמות (levels), 3 חיים ❤️, רצף (streak) עם בונוסים, וצלילי ארקייד מסונתזים.
- **קונפטי** — בכל תשובה נכונה, בסיום שלב, ובניצחון.
- **תעודת סיום** — נוצרת על canvas וניתנת להורדה כ-PNG, עם השם, הניקוד, הדיוק והדרגה.
- **שמירת התקדמות** — דרך `localStorage` (חוזרים בדיוק לאן שהפסקתם).
- **רספונסיבי** + תמיכה ב-`prefers-reduced-motion`.

## 📚 התוכן הנלמד

**שוק העבודה:** אוכלוסייה בגיל העבודה · כוח העבודה · מועסקים/מובטלים · שיעור השתתפות · שיעור תעסוקה · שיעור אבטלה · הסיפור הישראלי · תרגול שאלת מבחן מלאה.

**עוני:** שיטה מוחלטת מול יחסית · חציון מול ממוצע · קו העוני · שיעור העוני · **פער העוני** · **עומק העוני**.

---

## 🗂️ מבנה הקבצים

```
labor-market-poverty-game/
├── index.html     # שלד הדף וכל המסכים
├── styles.css     # עיצוב ארקייד-ניאון, RTL
├── app.js         # מנוע המשחק (ניקוד, חיים, קונפטי, צליל, תעודה)
├── data.js        # כל תוכן השיעור + מאגר השאלות וההסברים
└── README.md
```

> רוצים לערוך תוכן או להוסיף שאלות? כל זה נמצא ב-`data.js` בלבד — לא צריך לגעת בקוד המנוע.

---

## 🚀 הרצה מקומית

זהו אתר סטטי לחלוטין — אין צורך בבנייה (build) או בשרת backend.

האפשרות הכי פשוטה: לפתוח את `index.html` בדפדפן.
להרצה מלאה (מומלץ, כדי שטעינת הגופנים/הקונפטי תעבוד חלק) — שרת מקומי קטן:

```bash
# Python
python3 -m http.server 8000
# ואז לגלוש אל http://localhost:8000

# או Node
npx serve .
```

## 🌐 פריסה ל-GitHub Pages

```bash
git init
git add .
git commit -m "Add Labor Market & Poverty arcade game"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git push -u origin main
```

ואז: **Settings → Pages → Build and deployment → Source: _Deploy from a branch_ → Branch: `main` / `root`**.
תוך דקה האתר יהיה זמין בכתובת `https://<USERNAME>.github.io/<REPO>/`.

## 🔧 התאמה אישית

- **שאלות/תוכן:** ערכו את `data.js` (מבנה ברור עם הערות).
- **צבעים וגופנים:** משתני CSS ב-`:root` בתוך `styles.css`.
- **כמות חיים / XP לרמה:** קבועים בראש `app.js` (`MAX_LIVES`, `XP_PER_LEVEL`).

## 🛠️ טכנולוגיות

HTML5 · CSS3 (Grid/Flex, אנימציות, אפקטי CRT/scanlines) · Vanilla JavaScript (ES5-friendly) · Canvas (תעודה) · Web Audio API (צלילים) · [canvas-confetti](https://github.com/catdad/canvas-confetti).

ללא תלות ב-framework וללא שלב build. תלות חיצונית יחידה: ספריית הקונפטי וגופני Google — שתיהן נטענות מ-CDN ויש fallback אם הן חסומות.

## 📝 רישיון

חופשי לשימוש חינוכי. התוכן מבוסס על חומרי השיעור של המשתמש.
