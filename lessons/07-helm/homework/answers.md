# שיעור 7 — תשובות

> הערה על ה-chart: ב-`templates/` יש 14 קבצים ולא 13. מעבר ל-11 הקבצים של שיעור 6 ול-`backup-pvc` ו-`backup-cronjob`, יש גם את `app-config.yml` (ד7 של שיעור 6), כי ה-Deployments של backend ו-stats קוראים ממנו את `DB_HOST` ו-`BACKEND_URL`.

## ד6 — האפליקציה עבדה כשה-image היה שבור?

כן. אחרי `helm upgrade ... --set backend.image.tag=v999` נוצר pod חדש של backend ב-`ErrImageNeverPull`, אבל שלושת ה-pods הישנים נשארו `1/1 Running`. `/api/health` ו-`/api/products` המשיכו לענות, והאפליקציה בדפדפן עבדה רגיל. אחרי `helm rollback shop 2 -n shop` ה-pod השבור נמחק, וב-`helm history` יש 4 revisions, והאחרון `Rollback to 2` (צילום 2).

## ד9 — שאלות

**1. מה ההבדל בין chart ל-release?**
chart הוא התבנית: התיקייה `helm/shoplist`, עם `Chart.yaml`, `values.yaml` ו-`templates/`. release הוא התקנה אחת של chart ב-cluster, עם שם, namespace וערכים משלה. בבית התקנתי מאותו chart שני releases: `shop` ב-namespace `shop` (בדלת 30080) ו-`shop2` ב-namespace `shop2` (בדלת 30081). אותו עיצוב, שתי הזמנות.

**2. למה הסרנו את `namespace.yml`, ומה מחליף אותו?**
אם ה-namespace כתוב בתוך ה-chart, כל התקנה תנסה ליצור את אותו namespace, ואי אפשר להתקין את ה-chart פעמיים. ה-namespace הוא החלטה של מי שמתקינה, לא של ה-chart. מחליפים אותו `-n shop --create-namespace` בפקודת ה-install, ו-`{{ .Release.Namespace }}` בכל הקבצים, שמקבל את מה שנבחר ב-`-n`.

**3. ב-`values-big.yaml` שני ערכים בלבד. מאיפה כל השאר?**
מ-`values.yaml` של ה-chart. Helm תמיד מתחיל מברירות המחדל שב-`values.yaml`, ואז ממזג מעליו את מה שב-`-f`, ואחר כך את `--set`. מה שלא כתוב ב-`values-big.yaml`, כמו `nodePort: 30080` או ה-images, נשאר מ-`values.yaml`.

**4. למה האפליקציה עבדה גם כשה-image היה שבור?**
בגלל ה-rolling update וה-readinessProbe משיעור 6. ה-Deployment מחליף pods בהדרגה: הוא מוריד pod ישן רק אחרי שהחדש מוכן (`Ready`). ה-pod החדש אף פעם לא עלה, אז הישנים לא הוסרו. גם ה-Service שולח בקשות רק ל-pods שעברו readiness, ולכן ה-pod השבור לא קיבל אף בקשה.

**5. אחרי ה-rollback יש 4 revisions ולא 2. למה?**
ב-Helm ההיסטוריה רק מתווספת, ולא נמחקת. rollback הוא בעצם upgrade חדש, שמשתמש בערכים ובתבניות של revision 2. ככה ההיסטוריה מספרת את כל מה שקרה, כולל הניסיון השבור (3), ואפשר לחזור גם אליו או להבין מתי ולמה היה rollback.

**6. מה היה קורה לשלושת המוצרים בלי `helm.sh/resource-policy: keep`?**
`helm uninstall` מוחק את כל המשאבים שה-release יצר, כולל `postgres-pvc`. עם ה-PVC נמחק גם ה-volume שלו, ואיתו כל המסד. בהתקנה מחדש postgres היה עולה ריק, ו-`init.sql` היה יוצר טבלה ריקה. בפועל, עם הפתק, `uninstall` כתב `These resources were kept due to the resource policy`, וה-PVC נשאר (צילום 3).

**7. `{{ .Values.backend.replica }}`: Helm לא נתן שגיאה. מה קרה?**
ערך שלא קיים ב-values הוא פשוט ריק, ו-Helm מדפיס `replicas: ` בלי ערך. ‏`helm lint` עובר. Kubernetes מקבל שדה ריק ומשתמש בברירת המחדל, 1. כלומר `values-big.yaml` עם `replicas: 3` לא ישפיע, ותמיד יהיה pod אחד, בשקט. בדקתי את זה על עותק של ה-chart. מגלים את זה ב-`helm template ... | grep replicas` (שורה ריקה אחרי `replicas:`), או כשרואים ב-`kubectl get pods` פחות pods ממה שביקשנו.

**8. postgres עובר 512Mi זיכרון, או ליבה אחת של CPU?**
זיכרון: ה-kernel הורג את ה-container (`OOMKilled`), וה-kubelet מפעיל אותו מחדש. אם זה חוזר, הוא נכנס ל-`CrashLoopBackOff`. CPU: לא הורגים אותו, אלא מגבילים אותו (throttling): הוא מקבל רק את החלק שלו בזמן המעבד, ופשוט רץ לאט יותר. ההבדל: CPU אפשר "לקחת בחזרה" ולחלק מחדש בכל רגע, אבל זיכרון שכבר הוקצה אי אפשר לקחת מתהליך בלי להרוג אותו.

**9. למה הגיבוי הוא CronJob ולא Deployment?**
גיבוי הוא משימה שמתחילה, עושה `pg_dump` ונגמרת, ולכן צריך לרוץ לפי שעון. CronJob יוצר Job פעם בלילה, ה-pod מסתיים ב-`Completed`, וזו הצלחה. Deployment דואג שה-pod ירוץ **תמיד**: כשהגיבוי היה מסתיים, ה-container היה יוצא, ה-Deployment היה מפעיל אותו מחדש מיד, וכך שוב ושוב. היינו מקבלים גיבוי כל כמה שניות, ארונית שמתמלאת, ו-`CrashLoopBackOff` (ה-restarts מתארכים כי ה-container "נופל" כל הזמן).

---

## בונוס ד10 — שתי ShopList

```shell
helm install shop2 ./helm/shoplist -n shop2 --create-namespace --set frontend.nodePort=30081
```
`localhost:30080` מציג את שלושת המוצרים של `shop`, ו-`localhost:30081` מציג רק את `Coffee`, שהוספתי ל-`shop2`. לכל release יש namespace משלו, postgres ו-PVC משלו, ולכן גם מוצרים משלו. השמות `backend`, `postgres` וכו' זהים בשני ה-namespaces, וזה לא מתנגש, כי DNS בתוך ה-cluster פותר שם קודם בתוך ה-namespace של ה-pod. הדבר היחיד שהיה חייב להיות שונה הוא ה-`nodePort`, כי הוא אחד לכל ה-cluster. צילום: `screenshots/5-two-shoplists.png` (`helm list -A` ושתי האפליקציות).

## בונוס ד11 — סיסמה שחובה למלא

ב-`values.yaml`: `password: ""`. ב-`postgres-secret.yml`: `required`.
- `helm template shop ./helm/shoplist` נכשל עם `Error: execution error at (shoplist/templates/postgres-secret.yml:11:24): חסרה סיסמה: --set postgres.password=...`.
- עם `--set postgres.password=shoppass` עובד, ו-`helm upgrade shop ... --set postgres.password=shoppass` עלה ל-revision 2, והמוצרים במקום. `upgrade` בלי הסיסמה נכשל עם אותה הודעה.
- שיניתי ב-`Chart.yaml` את `version` ל-`0.2.0`, כי התבנית השתנתה.

**למה זה טוב יותר מסיסמה ב-`values.yaml`?** הסיסמה לא נשמרת ב-Git: מי שמתקינה מעבירה אותה בזמן ההתקנה (או מ-pipeline, ממשתנה סודי). אין ברירת מחדל "שעובדת" שכולם משתמשים בה בלי לשים לב, כמו `shoppass` בכל סביבה. ושכחה היא שגיאה ברורה בזמן ההתקנה, ולא Secret ריק ו-postgres שלא עולה.
