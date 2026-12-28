# customer-api demo workload. Build locally and import into k3d with:
#   docker build -t customer-api:demo infra/k3d/sample-app
#   k3d image import customer-api:demo -c rootcause-demo
FROM cgr.dev/chainguard/wolfi-base@sha256:0832f44406b8c9adac5783a829e2cae1daa7a7f32f56e61135f13151995385fc AS dependencies

RUN apk upgrade --available --no-cache \
    && apk add --no-cache python-3.12=3.12.16_git20261030-r0 py3.12-pip=26.2.2-r2 \
    && python3.12 -m venv /opt/venv
ENV PATH=/opt/venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

WORKDIR /app
COPY requirements.lock .
RUN pip install --no-cache-dir --require-hashes --only-binary=:all: -r requirements.lock \
    && pip check && pip uninstall --yes pip

FROM cgr.dev/chainguard/wolfi-base@sha256:0832f44406b8c9adac5783a829e2cae1daa7a7f32f56e61135f13151995385fc AS runtime
RUN apk upgrade --available --no-cache \
    && apk add --no-cache python-3.12=3.12.16_git20261030-r0
ENV PATH=/opt/venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
WORKDIR /app
COPY --from=dependencies /opt/venv /opt/venv
COPY requirements.lock .
COPY app.py .

EXPOSE 8080
# --threads so /work's time.sleep() calls don't serialize all requests
# behind a single worker thread -- lets WORKER_CONCURRENCY actually mean
# something under load-test traffic.
CMD ["gunicorn", "-w", "2", "--threads", "16", "-b", "0.0.0.0:8080", "app:app"]
