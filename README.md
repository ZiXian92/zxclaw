# ZXClaw

> Your personal AI assistant for news aggregation, article summarization, reminders, and task management.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

ZXClaw is an intelligent personal assistant powered by OpenClaw that helps you stay organized and informed. It collates news and tech articles from your favorite sources, provides concise summaries, manages your reminders, and keeps your tasks on track.

## Features

- 📰 **News Aggregation** - Collect articles from multiple sources automatically
- 📝 **Smart Summarization** - AI-powered summaries of lengthy articles and content
- ⏰ **Reminder Management** - Never miss important deadlines or events
- ✅ **Task Management** - Organize and prioritize your daily tasks
- 🤖 **Intelligent Assistant** - Natural language interaction with OpenClaw
- 🔔 **Notifications** - Stay updated with timely alerts

## Installation

### Prerequisites

- Linux (tested with rootless Podman)
- Podman 5+
- Podman Compose support (`podman compose version` should work)
- Git
- OpenSSL (`openssl`)

### Setup

1. Clone the repository:

```bash
git clone https://github.com/ZiXian92/zxclaw.git
cd zxclaw
```

2. Ensure compose support is available:

```bash
podman --version
podman compose version
```

3. Get your Telegram user ID and configure the allowlist:

**Get your Telegram user ID:**
- Open Telegram and search for `@userinfobot`
- Start a chat and send any message
- The bot will reply with your numeric user ID (e.g., `123456789`)

**Update the allowlist:**

Edit `deployments/local/docker-compose-overrides.yml`. Set the user ID on environment variable `TELEGRAM_ALLOW_FROM_USER_ID`. This controls who can interact with your bot.

4. Create a local, untracked compose override file `deployments/local/docker-compose-overrides.yml` for secrets.

5. Get and set required tokens (details in Configuration section), then generate the local override file:

```bash
read -rsp "OPENCLAW_GATEWAY_TOKEN (press Enter to auto-generate): " OPENCLAW_GATEWAY_TOKEN; echo
if [ -z "$OPENCLAW_GATEWAY_TOKEN" ]; then
  OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 32)"
fi

read -rsp "OLLAMA_API_KEY: " OLLAMA_API_KEY; echo
read -rsp "TELEGRAM_BOT_TOKEN: " TELEGRAM_BOT_TOKEN; echo
read -rsp "TELEGRAM_ALLOW_FROM_USER_ID: " TELEGRAM_ALLOW_FROM_USER_ID; echo

cat > deployments/local/docker-compose-overrides.yml <<EOF
services:
  openclaw:
    environment:
      OPENCLAW_GATEWAY_TOKEN: "${OPENCLAW_GATEWAY_TOKEN}"
      OLLAMA_API_KEY: "${OLLAMA_API_KEY}"
      TELEGRAM_BOT_TOKEN: "${TELEGRAM_BOT_TOKEN}"
      TELEGRAM_ALLOW_FROM_USER_ID="${TELEGRAM_ALLOW_FROM_USER_ID}"
EOF
```

6. Build and start locally:

```bash
podman compose \
  -f deployments/local/docker-compose.yml \
  -f deployments/local/docker-compose-overrides.yml \
  up -d --build --remove-orphans
```

7. Verify service status and logs:

```bash
podman compose \
  -f deployments/local/docker-compose.yml \
  -f deployments/local/docker-compose-overrides.yml \
  ps

podman compose \
  -f deployments/local/docker-compose.yml \
  -f deployments/local/docker-compose-overrides.yml \
  logs -f openclaw
```

8. Stop the stack:

```bash
podman compose \
  -f deployments/local/docker-compose.yml \
  -f deployments/local/docker-compose-overrides.yml \
  down
```

## Configuration

### Environment Variables

ZXClaw currently expects these environment variables:

- `OPENCLAW_GATEWAY_TOKEN`: shared token used by OpenClaw gateway auth.
- `OLLAMA_API_KEY`: API key used by the Ollama cloud provider.
- `TELEGRAM_BOT_TOKEN`: bot token used by the Telegram channel integration.

How to get each token:

1. `OPENCLAW_GATEWAY_TOKEN`

- Generate locally with `openssl rand -hex 32`.
- Keep it secret and share it only with trusted clients that call your gateway.

2. `OLLAMA_API_KEY`

- Sign in to `https://ollama.com`.
- Go to account settings/API keys and create a new key.
- Copy the key once and store it in your local secret manager.

3. `TELEGRAM_BOT_TOKEN`

- In Telegram, chat with `@BotFather`.
- Run `/newbot` and complete setup.
- Copy the generated token in the format `<bot_id>:<secret>`.

### Telegram Allowlist

The `deployments/common/openclaw.json` configuration file controls who can interact with your bot via the `channels.telegram.allowFrom` array. This must contain your Telegram numeric user ID (not username). Your Telegram user ID is passed in from environment variable `TELEGRAM_ALLOW_FROM_USER_ID`.

To get your Telegram user ID:
- Message `@userinfobot` in Telegram
- The bot will reply with your numeric user ID

### Configuration Files

- `deployments/common/openclaw.json`: Main configuration file with `${TELEGRAM_BOT_TOKEN}`, `${OLLAMA_API_KEY}`, `${OPENCLAW_GATEWAY_TOKEN}`, and `${TELEGRAM_ALLOW_FROM_USER_ID}` placeholders
- `deployments/local/docker-compose-overrides.yml`: Local-only file for environment variable values (not tracked in git)

## Project Structure

```
zxclaw/
├── build/
│   └── openclaw/
│       └── Dockerfile
├── deployments/
│   ├── common/
│   │   └── openclaw.json
│   └── local/
│       ├── docker-compose.yml
│       └── docker-compose-overrides.yml
├── scripts/
└── README.md
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with [OpenClaw](https://github.com/openclaw/openclaw)
- Inspired by the need for personalized information management
- Thanks to all contributors who help improve ZXClaw

## Support

- 📫 Issues: [GitHub Issues](https://github.com/ZiXian92/zxclaw/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/ZiXian92/zxclaw/discussions)
- 📧 Email: your.email@example.com

## Author

**Your Name** - [@ZiXian92](https://github.com/ZiXian92)

---

⭐ If you find ZXClaw helpful, please consider giving it a star on GitHub!
