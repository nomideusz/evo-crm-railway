# EvoFlow (segments, journeys, campaigns) in single-node mode: the API writes
# events straight to ClickHouse, no Kafka or Temporal. start.sh is the boot
# sequence from upstream's swarm stack, which Railway can't express as a
# multi-line command.

# upgrade: skip
FROM node:22.24.0-bookworm-slim AS node

FROM evoapicloud/evo-flow-community:1.2.0

# Upstream's 1.2.0 image has Node.js 20.20.2, which is end-of-life and has a memory
# corruption hole in its Brotli decoder (CVE-2026-111497) that a request can reach
# before EvoFlow checks who sent it. This is the official 22.24.0 binary for the same
# Debian release. Drop this step and the node stage once upstream's image has
# Node.js 22.23.4 or newer.
USER root
COPY --from=node /usr/local/bin/node /usr/local/bin/node
RUN ! ldd /usr/local/bin/node | grep "not found" \
 && test "$(node --version)" = v22.24.0 \
 && cd /app \
 && node -e 'require("@temporalio/core-bridge"); require("snappy"); require("typeorm"); require("express")'
USER nestjs

ENV NODE_ENV=production \
    RUN_MODE=api \
    QUEUE_MODE=direct \
    STORAGE_MODE=clickhouse \
    WRITE_MODE=ch-sync \
    BROKER_TYPE=rabbitmq \
    LOG_LEVEL=log \
    PORT=3334

COPY --chmod=755 start.sh /usr/local/bin/evoflow-start
CMD ["evoflow-start"]
