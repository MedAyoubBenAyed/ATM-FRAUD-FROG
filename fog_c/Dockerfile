FROM python:3.11-slim

WORKDIR /app

COPY fog_c/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY fog_c/ .
COPY certs/ /app/certs/

EXPOSE 8003

CMD ["python", "app.py"]
