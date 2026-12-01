# תשובות - שיעור 4

### 1
stats ו-backend באותה רשת ש-Compose יצר (`docker_default`), ו-Docker נותן DNS פנימי שמתרגם את השם `backend` לכתובת של ה-container. לכן stats פונה ל-`http://backend:5000` ולא צריך בשביל זה פורט פתוח החוצה.
הדפדפן לא מגיע ל-backend ישירות. הוא פונה ל-`localhost:8080/api/...`, ו-Nginx שב-frontend (שגם הוא באותה רשת) מעביר את הבקשה ל-backend.

### 2
המוצרים נשארו. התיקייה `/var/lib/postgresql/data` נשמרת ב-named volume (`postgres-data`), ו-`down` מוחק רק containers ורשת, לא named volumes.
עם `down -v` גם ה-volume נמחק. postgres עולה עם מסד ריק, `init.sql` רץ שוב ויוצר טבלה ריקה, והמוצרים הולכים.

### 3
זה bind mount. רואים את זה לפי הצד השמאלי: זה נתיב בתיקייה במחשב (`../sql/init.sql`) ולא שם של volume.
postgres מריץ את מה שב-`/docker-entrypoint-initdb.d` רק כשתיקיית הנתונים ריקה, כלומר רק בפעם הראשונה. אם משנים את `init.sql` אחרי שהמסד כבר נוצר, לא יקרה כלום, עד שמוחקים את הנתונים עם `down -v`.

### 4
```
docker network ls  ->  docker_default
docker volume ls   ->  docker_postgres-data
```
Compose שם לפני כל משאב את שם הפרויקט, ושם הפרויקט הוא שם התיקייה של הקובץ: `docker`. את הרשת לא הגדרנו, אז היא נקראת `default`. ה-volume נקרא `postgres-data` כמו שכתבנו ב-`volumes:` בסוף הקובץ.

### 5
ב-image הסופי יש Nginx, התוכן של `dist` (שלושת הקבצים אחרי ה-build) ו-`nginx.conf`. אין בו Node, אין את `build.js` ואין את קבצי המקור, כי כל השלב הראשון נזרק ורק `dist` מועתק ממנו.
אין `CMD` כי הוא עובר בירושה מ-`nginx:1.30-alpine`, שכבר מגדיר הרצה של Nginx.
ל-stats לא צריך multi-stage כי אין לו שלב בנייה. אותו Node שמריץ את `server.js` זה כל מה שהוא צריך, ואין חבילות או כלים שאפשר לזרוק בסוף.

### 6
| image | DISK USAGE | CONTENT SIZE |
|---|---|---|
| single | 101MB | 28.6MB |
| multi | 101MB | 28.6MB |
| kitchen | 244MB | 62.8MB |

`multi` כמעט באותו גודל כמו `single` כי שניהם בנויים על אותו `nginx:1.30-alpine` ומוסיפים רק כמה קבצים קטנים. מה שעושה את `kitchen` גדול זה Node, והוא נשאר בשלב הבנייה ולא מגיע ל-`multi`.

### 7
ב-location עם prefix, Nginx בוחר את ההתאמה הכי ארוכה. `/api/stats` יותר ארוך מ-`/api/`, אז הוא מנצח, לא משנה באיזה סדר הם כתובים בקובץ.
הלוכסן בסוף `http://backend:5000/` אומר ל-Nginx להחליף את החלק שהתאים (`/api/`) ב-`/`. ככה `/api/products` מגיע ל-backend בתור `/products`, שזה הנתיב שקיים ב-Flask. בלי הלוכסן הבקשה הייתה מגיעה כ-`/api/products` ומחזירה 404.

### בונוס (ד11)
הסיסמה נמצאת ב-`docker/.env`, וב-`docker-compose.yml` כתוב `${POSTGRES_PASSWORD}` בשני המקומות. `docker compose config` מראה `shoppass`, הכל עובד, ו-`.env` נמצא ב-`.gitignore`.
