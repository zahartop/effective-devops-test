FROM python:3.12-alpine

WORKDIR /app

COPY app.py .

RUN adduser -D -u 1000 appuser \
    && chown appuser:appuser /app

USER appuser

EXPOSE 8080

CMD ["python", "app.py"]
