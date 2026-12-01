# שיעור 6 — תשובות

**1. למה `-t shoplist-backend:local` ולא השמות של Compose (`docker-backend`)? ומה בלי `imagePullPolicy: Never`?**
השם `docker-backend` נוצר אוטומטית משם התיקייה של Compose, ואין לו תג קבוע (`latest`). הוא יכול להשתנות אם מריצים מתיקייה אחרת, ולא ברור ממנו מה הוא. שם משלנו עם תג מפורש (`local`) הוא שם יציב שאנחנו שולטות בו, ואותו כותבים ב-`image:`. בלי `imagePullPolicy: Never`, Kubernetes ינסה להוריד את `shoplist-backend` מ-Docker Hub. ה-image לא קיים שם, אז ה-pod ייתקע ב-`ErrImagePull` / `ImagePullBackOff`.

**2. פענוח `POSTGRES_PASSWORD`**
```shell
kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d
```
(ב-PowerShell: `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))`.) יצא `shoppass`. base64 הוא קידוד ולא הצפנה: כל מי שיכולה לקרוא את ה-Secret מפענחת אותו בפקודה אחת. האבטחה של Secret היא רק בהרשאות (RBAC): מי רשאית לקרוא אותו. ולכן גם לא שומרים ב-Git סיסמה אמיתית בתוך קובץ Secret.

**3. מחקנו את ה-pod של postgres והמוצרים נשארו. איזה קובץ אחראי? מה כן היה מוחק?**
`postgres-pvc.yml`. ה-PVC הוא "ארונית" שקיימת בנפרד מה-pod, וה-pod החדש מתחבר לאותה ארונית ב-`/var/lib/postgresql/data`. מה שכן מוחק את הנתונים: `kubectl delete pvc postgres-pvc -n shoplist`, או `kubectl delete namespace shoplist` (שמוחק את כל מה שבתוכו, כולל ה-PVC). זה המקביל ל-`docker compose down -v`.

**4. אין `depends_on`. מה אם ה-backend עולה לפני postgres?**
Kubernetes מרים את כל ה-pods במקביל, בלי סדר. ה-backend יעלה, אבל בקשות שצריכות את המסד ייכשלו עד ש-postgres מוכן. מה שמונע ממנו לקבל תנועה מוקדם מדי הוא ה-`readinessProbe`: כל עוד `/health` לא עונה, ה-pod לא נכנס ל-endpoints של ה-Service, ו-Nginx לא שולח אליו בקשות. אותו דבר ל-postgres: `pg_isready` מחליט מתי הוא נכנס ל-Service `postgres`. (ראיתי את זה בפועל: מיד אחרי מחיקת ה-pod של postgres, בקשה אחת ל-`/api/products` החזירה 500, ושלוש שניות אחר כך הכל עבד.)

**5. ד8: selector שגוי (`app: backnd`)**
בדפדפן הנורית של backend נהייתה אדומה, הרשימה לא נטענה, ו-`/api/health` החזיר `502 Bad Gateway` מ-Nginx. גם stats החזיר 502 (`backend unavailable`), כי גם הוא מדבר עם `backend`. ה-pods של backend **לא** נפלו: `kubectl get pods` הראה את שניהם `1/1 Running`. `kubectl get endpoints backend` הראה `<none>`, ו-`describe` הראה `Selector: app=backnd` ו-`Endpoints:` ריק. הסיבה: ה-Service מוצא pods לפי מדבקה ולא לפי שם, ואין אף pod עם התווית `app=backnd`. אחרי התיקון חזרו שתי הכתובות, והנוריות ירוקות.

**6. שיניתי ערך ב-`app-config` ועשיתי `apply`, אבל ה-backend רואה את הערך הישן. למה?**
משתני סביבה נקראים מה-ConfigMap רק כשה-container עולה. pod שכבר רץ לא מתעדכן, וה-Deployment עצמו לא השתנה, אז אין rollout. הפתרון:
```shell
kubectl rollout restart deployment/backend -n shoplist
```
שמחליף את ה-pods בחדשים, והחדשים קוראים את הערך החדש.

**7. כמה פעמים כתבתי `shoplist`? ומה עם `shoplist-test`?**
המילה `shoplist` מופיעה 18 פעמים ב-13 הקבצים. 13 מהן הן ה-namespace: `namespace: shoplist` בכל קובץ, ו-`name: shoplist` ב-`namespace.yml`. השאר הם שם המסד (ב-Secret וב-`pg_isready`) ושמות ה-images. כדי להריץ עותק ב-`shoplist-test` צריך לשנות את **כל 13 הקבצים**, ולשמור שתי גרסאות של אותם קבצים, שיתחילו להיות שונות זו מזו. בנוסף, ה-`nodePort: 30080` יתנגש, אז צריך לשנות גם אותו. זה בדיוק מה ש-Helm פותר: תבנית אחת, וה-namespace והערכים מגיעים מבחוץ.

---

## בונוס

**ד11: frontend מ-multi-stage.** שיניתי את ה-image ל-`shoplist-frontend:multi` והחלתי. ה-Deployment עשה rolling update: יצר pod חדש (`frontend-865f5d9b5d-...`), חיכה שיהיה `1/1 Running`, ורק אז העביר את הישן (`frontend-7664688996-...`) ל-`Terminating`. לכן לא הייתה שנייה שבה האפליקציה לא עבדה: תמיד היה לפחות pod אחד מוכן מאחורי ה-Service. בתחתית הדף מופיעה עכשיו השורה `Build: ...`, שנוספה ב-`build.js`, בשלב המטבח.

**ד12: livenessProbe.** הוספתי ל-backend `livenessProbe` עם `httpGet` ל-`/health:5000`, `initialDelaySeconds: 15`, `periodSeconds: 20`, `failureThreshold: 3`. ב-`kubectl describe pod -l app=backend` מופיעות שתי השורות, `Liveness:` ו-`Readiness:`.
- **רק readiness:** backend תקוע מפסיק לענות, ה-readiness נכשל, וה-pod יוצא מה-endpoints. הוא לא מקבל בקשות, אבל גם אף אחד לא מתקן אותו: הוא נשאר תקוע לנצח, ופחות pods עובדים.
- **גם liveness:** אחרי 3 כישלונות ברצף (כדקה), ה-kubelet הורג את ה-container ומפעיל אותו מחדש (`RESTARTS` עולה). אחרי שהוא עולה ו-readiness עובר, הוא חוזר לקבל בקשות.
- **למה liveness לא יבדוק את postgres:** liveness צריך לשאול "האם **התהליך שלי** חי", לא "האם כל מה שאני תלוי בו עובד". אם postgres נופל ו-liveness של backend בודק אותו, כל ה-backends ייכשלו ויופעלו מחדש שוב ושוב, בלי שזה יעזור בכלום (הבעיה ב-postgres), ונקבל לולאת restarts (`CrashLoopBackOff`). ה-`/health` שלנו מחזיר `ok` בלי לגעת במסד, וזה בדיוק מה שצריך.
