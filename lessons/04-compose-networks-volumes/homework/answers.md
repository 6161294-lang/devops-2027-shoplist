# שיעור 4 — תשובות

**1. ל-backend אין `ports`. איך stats מגיע אליו? ואיך הדפדפן מגיע אליו?**
stats ו-backend נמצאים באותה רשת ש-Compose יצר (`docker_default`), וה-DNS הפנימי של Docker מתרגם את השם `backend` לכתובת של ה-container. לכן stats פונה ל-`http://backend:5000` ולא צריך פורט פתוח למחשב. הדפדפן לא מגיע ל-backend ישירות: הוא פונה ל-`localhost:8080/api/...`, ו-Nginx ב-frontend (שנמצא באותה רשת) מעביר את הבקשה ל-backend.

**2. `down` ואז `up`: המוצרים נשארו? ומה עם `down -v`?**
נשארו. `/var/lib/postgresql/data` יושב על named volume (`postgres-data`), ו-`down` מוחק containers ורשת אבל לא named volumes. `down -v` מוחק גם את ה-volume, ואז postgres עולה עם מסד ריק, `init.sql` רץ מחדש, והמוצרים נמחקים.

**3. `../sql/init.sql:/docker-entrypoint-initdb.d/init.sql`: איזה סוג volume? מה אם משנים את `init.sql` אחרי שהמסד נוצר?**
זה bind mount. רואים את זה כי הצד השמאלי הוא נתיב במחשב (מתחיל ב-`../`) ולא שם של volume. ה-image של postgres מריץ את הקבצים ב-`/docker-entrypoint-initdb.d` רק כשתיקיית הנתונים ריקה, כלומר בעלייה הראשונה. שינוי אחרי זה לא ישפיע, עד `down -v` שמוחק את הנתונים.

**4. שם הרשת ושם ה-volume**
```
docker network ls   ->  docker_default
docker volume ls    ->  docker_postgres-data
```
Compose מוסיף לכל משאב את שם הפרויקט כקידומת. שם הפרויקט הוא כברירת מחדל שם התיקייה שבה נמצא הקובץ: `docker`. לרשת אין שם בקובץ, אז היא נקראת `default`. ה-volume נקרא `postgres-data`, כמו שהגדרנו ב-`volumes:` בסוף הקובץ.

**5. `Dockerfile.multistage`: מה יש ב-image הסופי ומה אין? למה אין `CMD`? למה ל-stats לא צריך multi-stage?**
יש: Nginx, תוכן `dist` (שלושת הקבצים אחרי הבנייה) ו-`nginx.conf`. אין: Node, `build.js` וקבצי המקור המקוריים, כי שלב `build` לא נכנס ל-image הסופי. אין `CMD` כי היא עוברת בירושה מ-`nginx:1.30-alpine`, שכבר מריץ את Nginx. ל-stats אין שלב בנייה: אותו Node שמריץ את `server.js` הוא כל מה שצריך, ואין חבילות או קבצי בנייה לזרוק, כך שאין מה לחסוך.

**6. שלושת הגדלים**

| image | DISK USAGE | CONTENT SIZE |
|---|---|---|
| `single` | 101MB | 28.6MB |
| `multi` | 101MB | 28.6MB |
| `kitchen` | 244MB | 62.8MB |

`multi` כמעט בגודל של `single` כי שניהם מבוססים על אותו `nginx:1.30-alpine`, ושניהם מוסיפים רק כמה קבצים קטנים. Node, שהוא רוב הגודל של `kitchen`, נשאר בשלב הבנייה ולא מגיע ל-`multi`.

**7. `nginx.conf`: למה `/api/stats` מגיע ל-stats? מה קורה ל-`/api/products` בגלל הלוכסן?**
ב-`location` עם prefix, Nginx בוחר את ההתאמה **הארוכה ביותר**. `/api/stats` ארוך מ-`/api/`, ולכן הוא מנצח, בלי קשר לסדר בקובץ. כש-`proxy_pass` מסתיים ב-URI (הלוכסן ב-`http://backend:5000/`), Nginx מחליף את החלק שהתאים ל-location (`/api/`) ב-`/`. לכן `/api/products` מגיע ל-backend בתור `/products`, שזה הנתיב שקיים ב-Flask. בלי הלוכסן ה-backend היה מקבל `/api/products` ומחזיר 404.

---

**בונוס ד11:** הסיסמה ב-`docker/.env`, וב-`docker-compose.yml` כתוב `${POSTGRES_PASSWORD}` בשני המקומות. `docker compose config` מציג `shoppass`, האפליקציה עובדת, ו-`.env` נמצא ב-`.gitignore`.
