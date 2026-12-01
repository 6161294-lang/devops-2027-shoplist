# תשובות - שיעור 7

הערה: ב-`templates/` יש 14 קבצים ולא 13. חוץ מ-11 הקבצים משיעור 6 ו-`backup-pvc`/`backup-cronjob`, השארתי גם את `app-config.yml` (ד7 משיעור 6), כי backend ו-stats לוקחים ממנו את `DB_HOST` ואת `BACKEND_URL`.

## ד6 - האפליקציה עבדה עם image שבור?

כן. אחרי `helm upgrade ... --set backend.image.tag=v999` נוצר pod חדש של backend ב-`ErrImageNeverPull`, אבל שלושת ה-pods הישנים נשארו `1/1 Running`. `/api/health` ו-`/api/products` המשיכו לענות והאפליקציה עבדה רגיל. אחרי `helm rollback shop 2 -n shop` ה-pod השבור נמחק, וב-`helm history` יש 4 revisions והאחרון הוא `Rollback to 2` (צילום 2).

## ד9 - שאלות

### 1
chart זו התבנית: התיקייה `helm/shoplist` עם `Chart.yaml`, `values.yaml` ו-`templates/`. release זו התקנה אחת של ה-chart ב-cluster, עם שם, namespace וערכים משלה.
דוגמה: מאותו chart התקנתי את `shop` ב-namespace `shop` (פורט 30080) ואת `shop2` ב-namespace `shop2` (פורט 30081). chart אחד, שני releases.

### 2
אם ה-namespace כתוב בתוך ה-chart, כל התקנה תנסה ליצור את אותו namespace, ואי אפשר יהיה להתקין את ה-chart פעמיים. איפה להתקין זו החלטה של מי שמתקינה, לא של ה-chart.
במקום זה יש `-n shop --create-namespace` בפקודת ה-install, ובכל הקבצים `{{ .Release.Namespace }}`, שמקבל את מה שנתנו ב-`-n`.

### 3
מ-`values.yaml` של ה-chart. Helm תמיד מתחיל מ-`values.yaml`, ממזג מעליו את מה שבקובץ `-f`, ואחרי זה את `--set`. כל מה שלא כתוב ב-`values-big.yaml`, כמו `nodePort: 30080` או ה-images, נשאר כמו ב-`values.yaml`.

### 4
בגלל ה-rolling update וה-readinessProbe משיעור 6. ה-Deployment מחליף pods בהדרגה, ומוריד pod ישן רק אחרי שהחדש מוכן. החדש אף פעם לא עלה, אז הישנים נשארו. וחוץ מזה ה-Service שולח בקשות רק ל-pods שעברו readiness, אז ה-pod השבור לא קיבל אף בקשה.

### 5
ב-Helm ההיסטוריה רק מתארכת, שום דבר לא נמחק ממנה. rollback הוא בעצם upgrade חדש שלוקח את הערכים והתבניות של revision 2, ולכן הוא מקבל מספר חדש (4). ככה רואים בהיסטוריה את כל מה שקרה, כולל הניסיון השבור (3).

### 6
`helm uninstall` מוחק את כל מה שה-release יצר, כולל `postgres-pvc`. כשה-PVC נמחק, גם ה-volume שלו נמחק, ואיתו כל המסד. בהתקנה מחדש postgres היה עולה ריק, `init.sql` היה יוצר טבלה ריקה, והמוצרים היו נעלמים.
עם ה-annotation, `uninstall` כתב `These resources were kept due to the resource policy` וה-PVC נשאר (צילום 3).

### 7
ערך שלא קיים ב-values יוצא פשוט ריק, אז Helm מדפיס `replicas: ` בלי כלום. גם `helm lint` עובר. Kubernetes מקבל שדה ריק ומשתמש בברירת המחדל, שזה 1. כלומר `replicas: 3` מ-`values-big.yaml` פשוט לא ישפיע, ותמיד יהיה pod אחד, בלי שום שגיאה.
אפשר לגלות את זה ב-`helm template ... | grep replicas` (רואים `replicas:` בלי ערך), או כשרואים ב-`kubectl get pods` פחות pods ממה שביקשנו.

### 8
זיכרון: אם postgres עובר את 512Mi, ה-kernel הורג את ה-container (`OOMKilled`) וה-kubelet מפעיל אותו מחדש. אם זה חוזר על עצמו הוא נכנס ל-`CrashLoopBackOff`.
CPU: אם הוא רוצה יותר מליבה אחת לא הורגים אותו, רק מגבילים (throttling). הוא מקבל רק את החלק שלו מהמעבד ורץ יותר לאט.
ההבדל הוא שאת ה-CPU אפשר לחלק מחדש כל רגע, אבל זיכרון שכבר נתפס אי אפשר לקחת מתהליך בלי להרוג אותו.

### 9
גיבוי זו משימה שמתחילה, עושה `pg_dump` ונגמרת, וצריכה לרוץ לפי שעה. CronJob יוצר Job פעם בלילה, ה-pod מסתיים ב-`Completed` וזה בדיוק מה שרוצים.
Deployment דואג שה-pod ירוץ כל הזמן. ברגע שהגיבוי היה מסתיים וה-container יוצא, ה-Deployment היה מפעיל אותו מחדש, וככה שוב ושוב. היינו מקבלים גיבוי כל כמה שניות, האחסון היה מתמלא, וה-pod היה נכנס ל-`CrashLoopBackOff`.

---

## בונוס ד10 - שתי ShopList

```shell
helm install shop2 ./helm/shoplist -n shop2 --create-namespace --set frontend.nodePort=30081
```
ב-`localhost:30080` רואים את שלושת המוצרים של `shop`, וב-`localhost:30081` רק את `Coffee` שהוספתי ל-`shop2`. לכל release יש namespace משלו, ובתוכו postgres ו-PVC נפרדים, אז גם המוצרים נפרדים.
השמות `backend`, `postgres` וכו' זהים בשני ה-namespaces ואין התנגשות, כי ה-DNS בתוך ה-cluster מחפש שם קודם כל ב-namespace של ה-pod. הדבר היחיד שהיה חייב להיות שונה זה ה-`nodePort`, כי הוא משותף לכל ה-cluster. צילום: `screenshots/5-two-shoplists.png`.

## בונוס ד11 - סיסמה חובה

ב-`values.yaml` שמתי `password: ""`, וב-`postgres-secret.yml` הוספתי `required`.
- `helm template shop ./helm/shoplist` נכשל עם: `execution error at (shoplist/templates/postgres-secret.yml:11:24): חסרה סיסמה: --set postgres.password=...`
- עם `--set postgres.password=shoppass` זה עובד. `helm upgrade shop ... --set postgres.password=shoppass` עלה ל-revision 2 והמוצרים נשארו. בלי הסיסמה ה-upgrade נכשל עם אותה הודעה.
- העליתי את `version` ב-`Chart.yaml` ל-`0.2.0`, כי התבנית השתנתה.

למה זה יותר טוב: הסיסמה לא נשמרת ב-Git, מי שמתקינה מעבירה אותה בזמן ההתקנה (או ה-pipeline מעביר אותה ממשתנה סודי). גם אין ברירת מחדל ש"עובדת" ושכולם משתמשים בה בלי לשים לב, כמו `shoppass` בכל סביבה. ואם שוכחים, מקבלים שגיאה ברורה כבר בהתקנה, ולא Secret ריק ו-postgres שלא עולה.
