FROM node:25-alpine

RUN <<EOF
  apk update
  apk add --no-cache \
    chromium-chromedriver \
    curl \
    dbus \
    dbus-x11 \
    linux-headers
  apk add --no-cache --virtual .build-deps \
    cmake \
    g++ \
    git \
    make \
    musl-dev \
    tzdata
  # Set timezone to Singapore
  mv /usr/share/zoneinfo/Asia/Singapore /etc/localtime
  echo "Asia/Singapore" > /etc/timezone
  # Set up dbus
  mkdir -p /run/dbus
  # Set up OpenClaw user
  adduser -D -u 2000 openclaw
  mkdir /home/openclaw/.openclaw
  chown -R openclaw:openclaw /home/openclaw /run/dbus
  # Install OpenClaw
  npm install -g openclaw@2026.3.7
  # Cleanup
  apk del .build-deps
  apk cache clean
  rm -rf /var/cache/apk/* /tmp/* /var/tmp/*
EOF

EXPOSE 18789
USER openclaw
WORKDIR /home/openclaw
ENTRYPOINT ["/usr/bin/dbus-run-session", "--", "/usr/local/bin/openclaw", "gateway"]
