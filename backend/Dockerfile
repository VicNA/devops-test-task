FROM python:3.12-slim

WORKDIR /app

RUN useradd --system --no-create-home appuser

COPY app.py .

EXPOSE 8080

USER appuser

CMD ["python", "app.py"]
