FROM python:3.11-alpine

RUN apk add --no-cache curl

RUN adduser -D -u 1001 -g serveruser serveruser && \
    mkdir -p /server && \
    chown serveruser:serveruser /server


WORKDIR /server
COPY --chown=serveruser:serveruser server.py .


EXPOSE 8080
USER serveruser
CMD ["python", "server.py"]
