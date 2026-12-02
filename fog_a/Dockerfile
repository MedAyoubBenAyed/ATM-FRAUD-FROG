FROM python:3.11-slim

WORKDIR /app

COPY fog_a/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY fog_a/ .
COPY certs/ /app/certs/

EXPOSE 8001

CMD ["python", "app.py"]
