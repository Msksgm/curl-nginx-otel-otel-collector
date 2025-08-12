FROM debian:bookworm-slim

# 必要ツール
RUN apt update && apt install -y --no-install-recommends \
    ca-certificates curl gnupg lsb-release && rm -rf /var/lib/apt/lists/*

# nginx.org 公式リポジトリを追加
RUN curl -fsSL https://nginx.org/keys/nginx_signing.key | gpg --dearmor -o /usr/share/keyrings/nginx-archive-keyring.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] http://nginx.org/packages/debian `lsb_release -cs` nginx" \
    > /etc/apt/sources.list.d/nginx.list

# NGINX と OTel モジュールをインストール
RUN apt update && apt install -y --no-install-recommends \
    nginx nginx-module-otel && rm -rf /var/lib/apt/lists/*

# NGINX フォアグラウンド起動
CMD ["nginx", "-g", "daemon off;"]
