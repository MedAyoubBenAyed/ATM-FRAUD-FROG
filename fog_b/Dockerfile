FROM python:3.11-slim

WORKDIR /app

COPY fog_b/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY fog_b/ .
COPY certs/ /app/certs/

EXPOSE 8002

CMD ["python", "app.py"]
