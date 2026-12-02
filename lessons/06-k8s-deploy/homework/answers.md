# שיעורי בית — שיעור 6: ShopList ב־Kubernetes

## 1. שמות ה־images

השתמשתי בשמות קבועים כמו `shoplist-backend:local` כדי שהשם שבניתי יתאים לשם שכתוב ב־Deployment. `imagePullPolicy: Never` מחייב שימוש ב־image מקומי. בלי ההגדרה הזו, אם ה־image חסר במחשב, Kubernetes עשוי לנסות למשוך אותו מ־registry.

## 2. פענוח ה־Secret

הפקודה לפענוח הסיסמה ב־PowerShell:

```powershell
$encoded = kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

Base64 הוא קידוד שאפשר לפענח בקלות. מי שיש לו גישה לערך המקודד יכול לקרוא את הסיסמה.

## 3. שמירת הנתונים

`postgres-pvc.yml` מגדיר אחסון מתמשך, ו־`postgres-deployment.yml` מחבר אותו ל־PostgreSQL. כשמחקתי את ה־Pod, ה־Pod החדש התחבר לאותו אחסון והמוצרים נשארו. הפקודה `kubectl delete pvc postgres-pvc -n shoplist` מוחקת את ה־PVC, והנתונים עלולים להימחק בהתאם למדיניות האחסון.

## 4. סדר עליית הרכיבים

אם ה־backend עולה לפני PostgreSQL, בקשות שצריכות את מסד הנתונים עלולות להיכשל זמנית. ה־readiness probe מסמן את ה־Pod כמוכן אחרי ש־`/health` מצליח. בפרויקט שלנו `/health` בודק שה־backend עונה, ולכן ייתכן שבשלב הזה מסד הנתונים עדיין לא מוכן.

## 5. ניסוי ה־selector

כששיניתי את ה־selector ל־`app: backnd`, הנורית של `backend` הפכה לאדומה. ה־Pods נשארו `Running`, אבל ב־`endpoints` הופיע `<none>` כי אף Pod לא התאים ל־selector. כשהחזרתי ל־`app: backend`, הכתובות חזרו והנורית שוב הייתה ירוקה.

## 6. עדכון ConfigMap

משתני הסביבה נקראים כשה־Pod עולה, ולכן `apply` על ה־ConfigMap לא מעדכן את המשתנים ב־Pods שכבר רצים. הפקודה `kubectl rollout restart deployment/backend -n shoplist` יוצרת Pods חדשים שקוראים את הערך המעודכן.

## 7. שם ה־namespace

ב־12 הקבצים המקוריים שם ה־namespace `shoplist` מופיע 12 פעמים: פעם אחת בתור `metadata.name` ב־`namespace.yml` ועוד 11 פעמים בתור `metadata.namespace`. כדי לעבור ל־`shoplist-test`, צריך לעדכן את שם ה־namespace ב־12 הקבצים המקוריים, וגם ב־`app-config.yml` שנוסף בד7. כלומר, בתיקייה הסופית מדובר ב־13 קבצים.