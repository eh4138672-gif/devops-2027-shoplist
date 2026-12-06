# שיעורי בית — שיעור 7: ShopList ב־Helm

## הערה על הפורט

ShopList משיעור 6 עדיין רץ אצלי ב־namespace בשם `shoplist`, ותופס את הדלת 30080. לכן התקנתי את ה־release בשם `shop` בדלת 30081, עם `--set frontend.nodePort=30081`, והוספתי את הדגל הזה לכל `install` ו־`upgrade`. מאותה סיבה, בבונוס ד10 ה־release בשם `shop2` רץ בדלת 30082.

## ד6 — האם האפליקציה עבדה כשה־image היה שבור?

כן. ה־pod החדש של ה־backend נתקע ב־`ErrImageNeverPull`, אבל שלושת ה־pods הישנים נשארו `1/1 Running`. בקשה ל־`/api/products` דרך הדלת 30081 החזירה `200`.

## ד9 — שאלות

### 1. מה ההבדל בין chart ל־release?

ה־chart הוא התבנית: התיקייה `helm/shoplist` עם `templates/` ו־`values.yaml`. ה־release הוא התקנה אחת של ה־chart ב־cluster, עם שם וערכים משלה. בשיעור, מאותו chart התקנו release בשם `shop` ב־namespace בשם `shop`, ואפשר להתקין ממנו release נוסף בשם `shop2`.

### 2. למה הסרנו את `namespace.yml` מה־chart, ומה מחליף אותו?

אם ה־namespace היה כתוב בתוך ה־chart, כל ההתקנות היו נכנסות לאותו namespace. במקומו, Helm יוצר את ה־namespace בעזרת `--create-namespace`, ובכל הקבצים כתוב `{{ .Release.Namespace }}`, שמקבל את השם שנבחר ב־`-n`.

### 3. מאיפה הגיעו כל שאר הערכים, למשל `nodePort`?

מ־`values.yaml` שבתוך ה־chart. Helm ממזג קודם את `values.yaml`, אחר כך את קובץ ה־`-f`, ובסוף את `--set`. מה שמופיע אחרון גובר. ב־`values-big.yaml` כתבתי רק את מה ששונה, וכל השאר נלקח מברירת המחדל.

### 4. למה האפליקציה עבדה גם כשה־image היה שבור?

ה־Deployment מחליף pods בהדרגה (rolling update). הוא לא מוחק pod ישן לפני שה־pod החדש מוכן, וה־readinessProbe של ה־pod השבור אף פעם לא עבר. לכן ה־Service המשיך לשלוח את הבקשות רק ל־pods הישנים שעובדים.

### 5. למה אחרי ה־rollback יש 4 revisions ולא 2?

`rollback` לא מוחק היסטוריה. הוא יוצר revision חדש עם הערכים של revision 2, ומסמן אותו `Rollback to 2`. כך נשמר תיעוד מלא של מה שקרה, כולל ה־revision השבור, ואפשר לחזור לכל אחד מהם.

### 6. מה היה קורה לשלושת המוצרים בד7 בלי `helm.sh/resource-policy: keep`?

`helm uninstall` היה מוחק גם את ה־PVC, ואיתו את הנתונים. בהתקנה מחדש היה נוצר PVC ריק, ורשימת המוצרים הייתה ריקה. עם הפתק, Helm כתב `These resources were kept due to the resource policy`, והמוצרים חזרו.

### 7. מה קרה עם `{{ .Values.backend.replica }}`, ואיך היא הייתה מגלה?

כתובת שלא קיימת ב־`values.yaml` מחזירה ערך ריק, בלי שגיאה. לכן נוצר `replicas:` בלי ערך, ו־Kubernetes השתמש בברירת המחדל, עותק אחד, גם כשביקשו 3. מגלים את זה עם `helm template`: מופיעה שורה ריקה אחרי `replicas:`.

### 8. מה יקרה ל־postgres מעבר ל־512Mi זיכרון, ומעבר לליבה אחת של CPU?

מעבר לתקרת הזיכרון, ה־container נהרג (`OOMKilled`) ו־Kubernetes מפעיל אותו מחדש. מעבר לתקרת ה־CPU הוא לא נהרג, אלא רק מואט (throttling). ההבדל הוא שאת זמן ה־CPU אפשר לחלק ולעכב, אבל זיכרון שכבר נתפס אי אפשר לקחת בחזרה בלי לעצור את התהליך.

### 9. למה הגיבוי הוא CronJob ולא Deployment?

הגיבוי הוא משימה שמסתיימת. CronJob יוצר Job בשעה שנקבעה, וה־Job מסתיים ב־`Completed`. Deployment דואג שה־pod ירוץ תמיד, ולכן אחרי כל גיבוי שהסתיים הוא היה מפעיל אותו מחדש, והגיבוי היה רץ שוב ושוב בלי הפסקה וממלא את הארונית בקבצים.

## בונוס ד11 — למה `required` טוב יותר מסיסמה שכתובה ב־`values.yaml`?

`values.yaml` נכנס לגיט, וכל מי שרואה את הריפו יכול לקרוא סיסמה שכתובה בו. עם `required` אין ברירת מחדל: מי שמתקין חייב להעביר את הסיסמה בזמן ההתקנה עם `--set`. אם הוא שכח, `helm template` ו־`helm install` נכשלים מיד עם ההודעה `חסרה סיסמה`, במקום להתקין בשקט מסד נתונים עם סיסמה ריקה.
