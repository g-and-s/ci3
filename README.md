# CI3GS

תוכנת סריקת הצ'קים של **G&S Payment Automation** לסורקי Panini.

CI3GS קוראת את פרטי הצ'ק (פס MICR, זיהוי תווים ותמונות), מפקידה לבנק ומעלה ל-[cheX](https://app.chex.co.il).

## הורדה – גרסה 7.1.0.7
- **[CI3GS_Setup-7.1.0.7.msi](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.7/CI3GS_Setup-7.1.0.7.msi)** – התקנה חדשה, או שדרוג של גרסה קודמת. השדרוג שומר את ההגדרות, את הארכיון ואת ההגדרות להעברת קבצים לבנק.
- **[ci3gs-7.1.0.7-update.zip](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.7/ci3gs-7.1.0.7-update.zip)** – חבילת עדכון. בדרך כלל אין צורך להוריד אותה: התוכנה מתעדכנת אוטומטית, ושואלת בהפעלה הבאה אם להתקין. במחשב בלי אינטרנט אפשר לעדכן מהקובץ דרך מסך "אודות" ← "עדכן גירסת תוכנה".
- **[SHA256SUMS.txt](releases/7.1.0.7/SHA256SUMS.txt)** – חתימות SHA-256 לבדיקת הקבצים.

**[מה חדש בגרסה 7.1.0.7](releases/7.1.0.7/)** · [כל הגרסאות](releases/)

## דרישות
- Windows עם ‎.NET Framework 4.5 ומעלה
- סורק צ'קים של Panini עם הדרייבר של Panini (VisionAPI)

## תמיכה
מוקד התמיכה של G&S: **03-6481150**

---

### English
CI3GS is G&S Payment Automation's Windows client for Panini cheque scanners. It reads cheques (MICR, OCR, images), deposits to the bank and uploads to cheX.
Download: [CI3GS_Setup-7.1.0.7.msi](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.7/CI3GS_Setup-7.1.0.7.msi) · all versions in [releases/](releases/). This repository holds installers only; the source code is private.
Support: +972-3-6481150.
