# image הבסיס: Python בגרסה מדויקת, בגודל מוקטן
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-image. כל הפקודות הבאות רצות ממנה
WORKDIR /app

# מעתיקים קודם רק את רשימת התלויות, כדי שה-cache יישמר כשרק הקוד משתנה
COPY requirements.txt .

# מתקינים את התלויות, בלי לשמור את קובצי ההורדה. הדגלים trusted-host נדרשים ברשת של נטפרי
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# מעתיקים את קוד השרת, אחרי שהתלויות כבר מותקנות
COPY app.py .

# מתעדים שהשרת מאזין על פורט 8000
EXPOSE 8000

# הפקודה שרצה כשה-container עולה, בצורת exec
CMD ["python", "app.py"]
