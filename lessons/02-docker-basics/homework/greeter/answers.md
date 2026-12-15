# שיעור 2 — תשובות על greeter

## 1. בניית ה-image

```shell
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
```

## 2. הרצה ברקע

```shell
docker run -d -p 9000:8000 --name greeter greeter:v1
```

9000 הוא הפורט במחשב, ו-8000 הוא הפורט שהשרת מאזין לו בתוך ה-container.

## 3. ברכה אחרת

מוסיפים `-e GREETING=Shalom` לפני שם ה-image:

```shell
docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1
```

## 4. מה הכתובת מחזירה

```json
{"message":"Shalom, Rivka!"}
```

## 5. מה נשאר ב-cache

`FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install` יסומנו `CACHED`, כי שום דבר בהם לא השתנה. `COPY app.py` ירוץ מחדש, כי הקובץ השתנה, ומרגע שצעד אחד משתנה גם הצעדים שאחריו לא נלקחים מה-cache. לכן מתקינים את התלויות לפני שמעתיקים את הקוד.
