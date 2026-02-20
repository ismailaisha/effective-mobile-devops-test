FROM python:3.11-slim

WORKDIR /app

RUN adduser --disabled-password appuser

COPY app.py .

EXPOSE 8080

USER appuser

CMD ["python", "app.py"]