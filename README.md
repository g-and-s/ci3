# CI3GS

תוכנת סריקת הצ'קים של **G&S Payment Automation** לסורקי Panini.

CI3GS קוראת את פרטי הצ'ק (פס MICR, זיהוי תווים ותמונות), מפקידה לבנק ומעלה ל-[cheX](https://app.chex.co.il).

## הורדה
את הגרסה האחרונה מורידים מדף **[Releases](https://github.com/g-and-s/ci3/releases/latest)**:

- **`CI3GS_Setup-<גרסה>.msi`** – התקנה חדשה, או שדרוג של גרסה קודמת. השדרוג שומר את ההגדרות, את הארכיון ואת ההגדרות להעברת קבצים לבנק.
- **`ci3gs-<גרסה>-update.zip`** – חבילת עדכון. בדרך כלל אין צורך להוריד אותה: התוכנה מתעדכנת אוטומטית, ושואלת בהפעלה הבאה אם להתקין. במחשב בלי אינטרנט אפשר לעדכן מהקובץ דרך מסך "אודות" ← "עדכן גירסת תוכנה".
- **`SHA256SUMS.txt`** – חתימות SHA-256 לבדיקת הקבצים.

מה חדש בכל גרסה: בהערות הגרסה בדף ה-Releases.

## דרישות
- Windows עם ‎.NET Framework 4.5 ומעלה
- סורק צ'קים של Panini עם הדרייבר של Panini (VisionAPI)

## תמיכה
מוקד התמיכה של G&S: **03-6481150**

---

### English
CI3GS is G&S Payment Automation's Windows client for Panini cheque scanners. It reads cheques (MICR, OCR, images), deposits to the bank and uploads to cheX.
Download the installer from [Releases](https://github.com/g-and-s/ci3/releases/latest). This repository holds releases only; the source code is private.
Support: +972-3-6481150.
