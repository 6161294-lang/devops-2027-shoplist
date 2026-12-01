# image בסיס של Python בגרסה מדויקת וקטנה
FROM python:3.11-slim
# תיקיית העבודה בתוך ה-container
WORKDIR /app
# קודם רק קובץ התלויות, כדי שה-cache של ההתקנה יישמר כשהקוד משתנה
COPY requirements.txt .
# התקנת Flask (עם trusted-host בגלל נטפרי)
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt
# עכשיו הקוד עצמו
COPY app.py .
# תיעוד: השרת מאזין בפורט 8000
EXPOSE 8000
# הפקודה שרצה כשה-container עולה, בצורת exec
CMD ["python", "app.py"]
