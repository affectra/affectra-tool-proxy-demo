FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a
COPY requirements.txt /tmp/
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --require-hashes --only-binary=:all: -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt
COPY notes_mcp.py descriptions.json /app/
WORKDIR /app
USER nobody
ENTRYPOINT ["/opt/venv/bin/python", "-I", "notes_mcp.py"]
