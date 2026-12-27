# CI3GS

תוכנת סריקת הצ'קים של **G&S Payment Automation** לסורקי Panini.

CI3GS קוראת את פרטי הצ'ק (פס MICR, זיהוי תווים ותמונות), מפקידה לבנק ומעלה ל-[cheX](https://app.chex.co.il).

## הורדה – גרסה 7.1.0.11
- **[Install_Ci3GS_7.1.0.11.zip](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.11/Install_Ci3GS_7.1.0.11.zip)** – התקנה חדשה, או שדרוג של גרסה קודמת. מחלצים את כל הקבצים ומפעילים את `CI3GS_Setup.bat`. השדרוג שומר את ההגדרות, את הארכיון ואת ההגדרות להעברת קבצים לבנק.
- **[ci3gs-7.1.0.11-update.zip](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.11/ci3gs-7.1.0.11-update.zip)** – חבילת עדכון. בדרך כלל אין צורך להוריד אותה: התוכנה מתעדכנת אוטומטית, ושואלת בהפעלה הבאה אם להתקין. במחשב בלי אינטרנט אפשר לעדכן מהקובץ דרך מסך "אודות" ← "עדכן גירסת תוכנה".
- **[SHA256SUMS.txt](releases/7.1.0.11/SHA256SUMS.txt)** – חתימות SHA-256 לבדיקת הקבצים.

**קישורים קבועים לגרסה האחרונה** (הכתובת לא משתנה בין גרסאות):
- התקנה: https://github.com/g-and-s/ci3/raw/main/latest/Install_Ci3GS.zip
- עדכון: https://github.com/g-and-s/ci3/raw/main/latest/ci3gs-update.zip

**[מה חדש בגרסה 7.1.0.11](releases/7.1.0.11/)** · [כל הגרסאות](releases/)

## דרישות
- Windows עם ‎.NET Framework 4.5 ומעלה
- סורק צ'קים של Panini. ההתקנה מורידה את הדרייבר של Panini (VisionAPI) אם הוא לא מותקן. למחשב בלי אינטרנט: מורידים מראש את [קובץ הדרייברים](https://github.com/g-and-s/ci3/raw/main/drivers/panini-vapi-2026.12.zip) ושמים אותו, בלי לחלץ, ליד `CI3GS_Setup.bat`

## תמיכה
מוקד התמיכה של G&S: **03-6481150**

---

### English
CI3GS is G&S Payment Automation's Windows client for Panini cheque scanners. It reads cheques (MICR, OCR, images), deposits to the bank and uploads to cheX.
Download: [Install_Ci3GS_7.1.0.11.zip](https://github.com/g-and-s/ci3/raw/main/releases/7.1.0.11/Install_Ci3GS_7.1.0.11.zip) (extract, then run `CI3GS_Setup.bat`) · all versions in [releases/](releases/). This repository holds installers only; the source code is private.
Support: +972-3-6481150.
