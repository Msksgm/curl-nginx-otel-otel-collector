FROM nginx:1.27-bookworm

# OpenTelemetryモジュールをインストール
RUN apt update && apt install -y --no-install-recommends \
    nginx-module-otel \
    && rm -rf /var/lib/apt/lists/*
