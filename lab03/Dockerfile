FROM postgres:15-bookworm

ARG APT_MAX_FUTURE_TIME=10

RUN apt-get -o Acquire::Max-FutureTime="$APT_MAX_FUTURE_TIME" update \
    && apt-get install -y --no-install-recommends curl python3-venv \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/patroni-venv \
    && /opt/patroni-venv/bin/pip install --no-cache-dir 'patroni[zookeeper]' psycopg2-binary

COPY postgres0.yml postgres1.yml /
ENV PATH="/opt/patroni-venv/bin:$PATH"
USER postgres
