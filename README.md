# Spec-Driven Development — מצגות

שתי מצגות HTML עצמאיות שמסבירות את שיטת **SDD (Spec-Driven Development)** — פיתוח מונחה-מפרט.
נפתחות בדפדפן, בלי התקנה ובלי תלות חיצונית.

## צפייה מיידית

| מצגת | קישור חי |
|---|---|
| **מצגת בליץ** — גרסה קצרה לפורום הנהלה | https://muatom.github.io/sdd-method-deck/blitz.html |
| **מצגת SDD מלאה** — 16 שקפים | https://muatom.github.io/sdd-method-deck/full.html |
| דף הנחיתה (שתיהן) | https://muatom.github.io/sdd-method-deck/ |

## משיכה מקומית

```
git clone https://github.com/muatom/sdd-method-deck.git
cd sdd-method-deck
open index.html
```

הריפו עצמאי לחלוטין — הפונטים, ה-CSS והתמונות כולם בפנים. אין CDN ואין קריאות רשת.

## מה יש כאן

```
index.html          דף נחיתה עם קישור לשתי המצגות
blitz.html          מצגת בליץ (גרסה קצרה)
full.html           מצגת SDD מלאה
brand/              מערכת העיצוב — CSS, פונטים, לוגואים
  fonts.css           הצהרות @font-face
  colors_and_type.css טוקנים: צבעים וטיפוגרפיה
  deck.css            עיצוב השקף
  components.css      פריסות ספציפיות לשקפים
  fonts/              קבצי הפונט (OTF)
assets/screens/     צילומי מסך מהפלואו (קייס-סטדי)
assets/qr-repo.png  QR לריפו הזה
```

## ניווט במצגת

- **מחשב:** חיצים ←/→, מקש רווח, או הכפתורים בתחתית השקף
- **מובייל:** החלקה, או הכפתורים
- **קישור ישיר לשקף:** `#s7` בסוף ה-URL
- **המרה ל-PDF:** הדפסה מהדפדפן → Landscape, עם רקעים (Background graphics)

## עריכה

הקבצים הם HTML ו-CSS רגילים. פתיחה של התיקייה ב-Claude Code או בכל עורך מאפשרת לשנות
תוכן ועיצוב ישירות — הטוקנים של הצבעים והטיפוגרפיה מרוכזים ב-`brand/colors_and_type.css`.
