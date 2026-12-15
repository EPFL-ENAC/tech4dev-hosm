# Wolfi base: the Debian base carried thousands of HIGH and CRITICAL findings.
# Wolfi uses glibc, so the manylinux wheels of opencv and pyvips-binary work. The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063

COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /usr/local/bin/uv

# apk upgrade takes the Wolfi fixes that came out after the base image was published.
RUN apk upgrade --no-cache \
	&& apk add --no-cache python-3.13 libstdc++

ENV VIRTUAL_ENV=/opt/venv \
	PATH=/opt/venv/bin:$PATH

WORKDIR /app

COPY uv.lock pyproject.toml /app/
COPY start.sh /app/
COPY api /app/api

# Install the exact versions of uv.lock: a fresh resolve took SQLAlchemy 2.1 without greenlet, and the app did not start.
RUN uv venv --python /usr/bin/python3.13 /opt/venv \
	&& uv export --frozen --no-dev --no-emit-project --output-file /tmp/requirements.txt \
	&& uv pip install --no-cache-dir --requirement /tmp/requirements.txt \
	&& uv pip install --no-cache-dir --no-deps -e /app \
	&& rm /tmp/requirements.txt

ENTRYPOINT ["sh", "start.sh"]
