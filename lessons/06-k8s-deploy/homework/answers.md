# תשובות - שיעור 6

### 1
את השם `docker-backend` Compose המציא לבד משם התיקייה, ובלי תג (כלומר `latest`). אם מריצים מתיקייה אחרת השם משתנה, וגם לא ברור מהשם מה זה. עם `-t shoplist-backend:local` יש לנו שם קבוע עם תג, ואותו כותבים ב-`image:`.
בלי `imagePullPolicy: Never` Kubernetes ינסה להוריד את `shoplist-backend` מ-Docker Hub. ה-image לא קיים שם, אז ה-pod ייתקע ב-`ErrImagePull` ואחר כך ב-`ImagePullBackOff`.

### 2
```shell
kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d
```
יצא `shoppass`. (ב-PowerShell אפשר עם `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))`.)
זה אומר ש-base64 הוא רק קידוד ולא הצפנה. כל מי שיכולה לקרוא את ה-Secret מפענחת אותו בשורה אחת. ההגנה היחידה היא ההרשאות (RBAC), כלומר מי בכלל מורשית לקרוא Secrets. לכן גם לא שמים ב-Git קובץ Secret עם סיסמה אמיתית.

### 3
`postgres-pvc.yml`. ה-PVC קיים בנפרד מה-pod, וה-pod החדש מתחבר לאותו אחסון ב-`/var/lib/postgresql/data`.
מה שכן היה מוחק את המוצרים: `kubectl delete pvc postgres-pvc -n shoplist`, או `kubectl delete namespace shoplist` (שמוחק את כל מה שיש בו, כולל ה-PVC). זה כמו `docker compose down -v`.

### 4
ב-Kubernetes כל ה-pods עולים במקביל בלי סדר. אם backend עולה לפני postgres הוא עדיין רץ, אבל בקשות שצריכות את המסד נכשלות עד ש-postgres מוכן.
מה שמונע ממנו לקבל בקשות מוקדם מדי זה ה-`readinessProbe`. כל עוד הבדיקה לא עוברת, ה-pod לא נכנס ל-endpoints של ה-Service, ו-Nginx לא שולח אליו כלום. אותו דבר ל-postgres עם `pg_isready`.
ראיתי את זה בפועל: מיד אחרי מחיקת ה-pod של postgres בקשה אחת ל-`/api/products` החזירה 500, ואחרי כמה שניות הכל חזר לעבוד.

### 5
אחרי שהחלפתי ל-`app: backnd`, בדפדפן הנורית של backend נהייתה אדומה, הרשימה לא נטענה ו-`/api/health` החזיר `502 Bad Gateway` מ-Nginx. גם stats החזיר 502 (`backend unavailable`) כי גם הוא פונה ל-`backend`.
ה-pods של backend לא נפלו. `kubectl get pods` הראה את שניהם `1/1 Running`.
`kubectl get endpoints backend` הראה `<none>`, וב-`describe` היה `Selector: app=backnd` ו-`Endpoints:` ריק. הסיבה היא שה-Service מחפש pods לפי label ולא לפי שם, ואין אף pod עם `app=backnd`.
אחרי התיקון שתי הכתובות חזרו ל-endpoints והנוריות חזרו להיות ירוקות.

### 6
משתני סביבה נקראים מה-ConfigMap רק כשה-container עולה. pod שכבר רץ לא מקבל את הערך החדש, וה-Deployment עצמו לא השתנה, אז גם אין rollout.
הפתרון:
```shell
kubectl rollout restart deployment/backend -n shoplist
```
זה מחליף את ה-pods בחדשים, והחדשים קוראים את הערך המעודכן.

### 7
המילה `shoplist` מופיעה 18 פעמים ב-13 הקבצים. 13 מהן הן ה-namespace: `namespace: shoplist` בכל קובץ, ו-`name: shoplist` ב-`namespace.yml`. השאר זה שם המסד (ב-Secret וב-`pg_isready`) והשמות של ה-images.
בשביל עותק ב-`shoplist-test` צריך לשנות את כל 13 הקבצים, ולהחזיק שני עותקים של אותם קבצים שיתחילו להיות שונים אחד מהשני עם הזמן. חוץ מזה צריך לשנות את `nodePort: 30080`, כי שני Services לא יכולים להשתמש באותו פורט. בשביל זה בדיוק יש Helm: תבנית אחת, וה-namespace והערכים מגיעים מבחוץ.

---

## בונוס

### ד11 - frontend עם multi-stage
החלפתי ל-`shoplist-frontend:multi` ועשיתי apply. ה-Deployment עשה rolling update: יצר pod חדש (`frontend-865f5d9b5d-...`), חיכה שיהיה `1/1 Running`, ורק אחרי זה העביר את הישן (`frontend-7664688996-...`) ל-`Terminating`. ככה כל הזמן היה לפחות pod אחד מוכן מאחורי ה-Service, ולא היה רגע שהאפליקציה לא עבדה.
בתחתית הדף מופיעה עכשיו השורה `Build: ...`, שמגיעה מ-`build.js` בשלב הבנייה.

### ד12 - livenessProbe
הוספתי ל-backend `livenessProbe` עם `httpGet` ל-`/health` בפורט 5000, `initialDelaySeconds: 15`, `periodSeconds: 20`, `failureThreshold: 3`. ב-`kubectl describe pod -l app=backend` מופיעות שתי השורות, `Liveness:` ו-`Readiness:`.
- רק readiness: backend שנתקע מפסיק לענות, ה-readiness נכשל וה-pod יוצא מה-endpoints. הוא לא מקבל בקשות, אבל גם אף אחד לא מתקן אותו. הוא נשאר תקוע ופשוט יש פחות pods שעובדים.
- עם liveness: אחרי 3 כישלונות ברצף (בערך דקה) ה-kubelet הורג את ה-container ומפעיל אותו מחדש, ו-`RESTARTS` עולה. כשהוא עולה וה-readiness עובר, הוא חוזר לקבל בקשות.
- liveness לא צריך לבדוק את postgres כי הוא אמור לבדוק רק אם התהליך עצמו חי, לא אם כל מה שהוא תלוי בו עובד. אם postgres נופל ו-liveness של backend בודק אותו, כל ה-backends יופעלו מחדש שוב ושוב בלי שזה יעזור (הבעיה בכלל ב-postgres), ונגיע ל-`CrashLoopBackOff`. ה-`/health` שלנו מחזיר `ok` בלי לגשת למסד, וזה בדיוק מה שצריך.
