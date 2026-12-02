כששיניתי את ה־selector ל־`app: backnd`, הנורית של backend הפכה לאדומה. ה־Pods נשארו Running, אבל ב־`endpoints` הופיע <none> כי אף Pod לא התאים ל־selector. כשהחזרתי ל־`app: backend`, הכתובות חזרו והנורית שוב הייתה ירוקה.


שמות ה־images — נתנו ל־images שמות קבועים כדי שיתאימו לשמות ב־Deployments. imagePullPolicy: Never מחייב שימוש ב־image מקומי. בלי ההגדרה הזו, Kubernetes יכול לנסות למשוך את ה־image אם הוא חסר במחשב.

פענוח ה־Secret — הערך מקודד ב־Base64, וכל מי שיש לו גישה לערך המקודד יכול לפענח אותו. אם עדיין לא פענחת, זו הפקודה ב־PowerShell. בתשובה כתבי את הפקודה ואת המסקנה.
$encoded = kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))


שמירת הנתונים — postgres-pvc.yml מגדיר את האחסון המתמשך, ו־`postgres-deployment.yml` מחבר אותו ל־PostgreSQL. מחיקת ה־PVC באמצעות kubectl delete pvc postgres-pvc -n shoplist עלולה למחוק את האחסון ואת הנתונים, בהתאם למדיניות האחסון. זו תשובה לשאלה בקובץ, אין צורך להריץ את פקודת המחיקה.

סדר עליית הרכיבים — ה־backend יכול לעלות לפני PostgreSQL, ובקשות שצריכות את המסד עלולות להיכשל זמנית. ה־readiness probe מונע מה־Service לשלוח בקשות ל־Pod עד ש־`/health` עונה בהצלחה. בקוד של הפרויקט, /health בודק שה־backend עונה, ולכן עדיין ייתכן שהמסד טרם מוכן. קוד ה־backend

ניסוי ה־selector — אם זה מה שראית, כתבי שכאשר שינית ל־`app: backnd`, הנורית הפכה לאדומה והופיע <none> ב־`endpoints`, בזמן שה־Pods נשארו Running. אחרי שהחזרת ל־`app: backend`, כתובות ה־Pods חזרו והנורית חזרה לירוק.

עדכון ConfigMap — משתני הסביבה נטענים כשה־Pod עולה. אם שיניתי ערך ב־`app-config` והרצתי apply, צריך להפעיל מחדש את ה־Deployment כדי שה־Pods החדשים יקבלו את הערך המעודכן. לדוגמה, kubectl rollout restart deployment/backend -n shoplist.

שם ה־namespace — ב־12 הקבצים המקוריים השם shoplist מופיע כ־`metadata.name` בקובץ namespace.yml, וכ־`metadata.namespace` ב־11 הקבצים האחרים. כדי לשכפל את הפריסה ל־`shoplist-test`, צריך לעדכן את שם ה־namespace ב־12 הקבצים המקוריים, וגם ב־`app-config.yml` שנוסף בד7.