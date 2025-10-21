FROM acryldata/datahub-actions:v1.3.0

USER root

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*


COPY ./ca.crt /usr/local/share/ca-certificates/trino-local.crt
RUN chmod 0644 /usr/local/share/ca-certificates/trino-local.crt

RUN update-ca-certificates

ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt

USER datahub
