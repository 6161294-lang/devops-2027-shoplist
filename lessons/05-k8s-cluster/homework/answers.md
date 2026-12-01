# שיעור 5 — תשובות

## חלק א — מפת ה-cluster

האנלוגיה: רשת קונדיטוריות. יש הנהלה ראשית, ויש סניפים (מטבחים) שבהם אופים בפועל.

| רכיב | איפה הוא רץ (הנהלה / כל node) | מה הוא עושה, במשפט אחד | אנלוגיה |
|---|---|---|---|
| API server | הנהלה | הדלת היחידה ל-cluster: כל פקודה של `kubectl` וכל רכיב אחר מדברים רק דרכו, והוא בודק ושומר את הבקשות. | הדלפק של המזכירות: כל הזמנה נכנסת רק דרכו, ואף אחד לא נכנס ישר למשרד. |
| etcd | הנהלה | מסד נתונים שבו נשמר המצב הרצוי והמצב הנוכחי של כל ה-cluster. | ספר ההזמנות הרשמי: מה שלא כתוב בו, לא קיים. |
| scheduler | הנהלה | מחליט על איזה node ירוץ כל pod חדש, לפי מקום פנוי ודרישות. | סדרן העבודה שמחליט באיזה סניף יאפו כל עוגה, לפי מי שפנוי. |
| controller manager | הנהלה | לולאות בקרה שמשוות כל הזמן בין הרצוי לקיים ומתקנות (למשל מוסיפות pods כשחסר). | מנהל המשמרת שעובר על הוויטרינה, ואם חסרה עוגה מההזמנה הקבועה, מזמין חדשה. |
| kubelet | כל node | הסוכן על ה-node: מקבל מה-API server אילו pods צריכים לרוץ אצלו, מריץ אותם ומדווח על המצב. | השף האחראי בכל סניף: מקבל את רשימת העוגות מההנהלה, דואג שייאפו ומדווח בחזרה. |
| container runtime | כל node | התוכנה שבאמת מורידה images ומריצה containers (ב-Docker Desktop זה Docker). | התנור: הוא זה שאופה בפועל, השף רק אומר לו מה. |
| kube-proxy | כל node | מגדיר את חוקי הרשת ב-node, כך שפנייה לכתובת של Service תגיע לאחד מה-pods שמאחוריו. | המרכזנייה בכל סניף: מעבירה שיחה למספר של "קונדיטור" לאחד הקונדיטורים שזמינים עכשיו. |
| coredns | בתוך ה-cluster, כ-pods ב-`kube-system` | שרת DNS פנימי שמתרגם שם של Service (כמו `backend`) לכתובת IP. | ספר הטלפונים הפנימי. זה בדיוק הרעיון "השם הוא הכתובת" משיעור 4, רק ברמת ה-cluster. |

## חלק ב — תרחישים

**1. scale.**
`kubectl` שולח ל-API server בקשה לשנות את `replicas` ב-Deployment `web` ל-4, וה-API server שומר את זה ב-etcd. ה-controller manager (ה-ReplicaSet controller) רואה שרצויים 4 ויש 2, ויוצר שני אובייקטי pod חדשים דרך ה-API server. ה-scheduler רואה pods בלי node, ומשבץ כל אחד ל-node מתאים. ה-kubelet באותו node רואה pod ששובץ אליו, ומבקש מה-container runtime להריץ את ה-container. כשה-container עולה, ה-kubelet מדווח `Running` ל-API server, ויש 4 pods.

**2. שלוש בלילה.**
אם רק ה-container קרס, ה-kubelet על ה-node מזהה את זה ומפעיל אותו מחדש באותו pod (לפי `restartPolicy: Always`), ו-`RESTARTS` עולה ב-1. אף אחד לא צריך להתעורר. אם מישהי מחקה את ה-pod כולו, ה-kubelet כבר לא אחראי עליו. ה-controller manager רואה שיש פחות pods מ-`replicas`, יוצר pod חדש, ה-scheduler משבץ אותו, וה-kubelet מריץ אותו. ה-pod החדש מקבל שם ו-IP חדשים, אבל ה-Service ממשיך להפנות אליו לפי התווית.

**3. node נכבה.**
ה-kubelet של node 2 מפסיק לדווח, וה-control plane מסמן את ה-node כ-`NotReady`. אחרי זמן המתנה, ה-pods שרצו עליו מסומנים למחיקה, וה-controller manager יוצר במקומם pods חדשים, שה-scheduler משבץ על node 1 ו-node 3. ב-Docker Desktop יש node אחד, שהוא גם ההנהלה. אם המחשב נכבה, נכבה כל ה-cluster, ואין לאן להעביר. כשהמחשב עולה שוב, ה-cluster עולה, ומרים שוב את מה שכתוב ב-etcd.

**4. מהכיתה לענן.**
`imagePullPolicy: Never` אומר להשתמש רק ב-image שכבר נמצא על ה-node. ב-EKS ה-nodes הם מחשבים אחרים בענן, ואין עליהם את ה-images שבנינו במחשב, ולכן נקבל `ErrImageNeverPull`. צריך לדחוף את ה-images ל-registry (למשל ECR או Docker Hub), לכתוב ב-`image:` את השם המלא שלהם שם, ולהוריד את `Never` (או `IfNotPresent`). `NodePort` בענן פותח פורט על כל node, אבל ה-nodes בדרך כלל ברשת פרטית, וממילא זו לא כתובת נוחה למשתמשים. במקום זה משתמשים ב-`LoadBalancer`, או ב-Ingress.

**5. pod בודד.**
`kubectl run` יוצר pod "יתום", שאין אף controller שאחראי עליו. כשמוחקים אותו, אף אחד לא משווה לרצוי, אז הוא לא חוזר. ה-pods של `web` שייכים ל-ReplicaSet של Deployment, שדואג שתמיד יהיו בדיוק `replicas` pods, ולכן כשאחד נמחק נוצר חדש. כדי ש-stats יחזור תמיד, מריצים אותו כ-Deployment (עם `replicas: 1` לפחות), ולא כ-pod בודד.

## בונוס — `replicas: 0`

ה-Deployment מוחק את כל ה-pods, אבל הוא עצמו נשאר (`0/0`). ה-Service ממשיך להתקיים, עם אותו `ClusterIP` ואותו `30090`, כי הוא משאב נפרד ולא תלוי במספר ה-pods. אבל אין לו לאן להעביר: ב-`kubectl get endpoints greeter` כתוב `<none>`. בדקתי: אחרי שה-pods נמחקו, `curl localhost:30090/hello/Shoshi` החזיר שגיאה (`Empty reply from server`), והדפדפן לא מקבל תשובה. מעניין: בשניות הראשונות עוד קיבלתי תשובה, כי ה-pods היו ב-`Terminating` ועוד לא נסגרו.
