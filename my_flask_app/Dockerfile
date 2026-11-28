# syntax=docker/dockerfile:1.28
FROM python:3.15.2-slim

USER root
RUN apt-get update && \
    apt-get upgrade -y --no-install-recommends && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Takumi Guard (Shisho Guard) 経由で PyPI を取得しサプライチェーン攻撃を防ぐ。
# トークンは BuildKit secret (takumi_guard_token) でマウントし、イメージ層へは焼き込まない。
# トークン未設定時は匿名モード (registry のみ) でフォールバックする。
# pip はベースイメージ同梱のままだと、pip 内部に同梱された urllib3 / msgpack が古く
# 脆弱性を抱えることがある（python:3.15.2-slim では urllib3 2.7.0 / msgpack 1.1.2）。
# pip-review が pip も上げるかに頼らず、app_measure と同じく最初に明示的に上げる。
RUN --mount=type=secret,id=takumi_guard_token \
    TG_TOKEN="$(grep -vE '^[[:space:]]*#' /run/secrets/takumi_guard_token 2>/dev/null | grep -oE 'tg_[A-Za-z0-9_]+' | head -n1)"; \
    export PIP_INDEX_URL="https://${TG_TOKEN:+token:${TG_TOKEN}@}pypi.flatt.tech/simple/"; \
    pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir redis flask Flask-HTTPAuth gunicorn pip-review && \
    pip-review --auto
