<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/jessica0923-huischoolclasstools/hindsight-log"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="jessica0923-huischoolclasstools/hindsight-log star, fork and clone history" src="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/jessica0923-huischoolclasstools/hindsight-log"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="jessica0923-huischoolclasstools/hindsight-log sponsor" src="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/jessica0923-huischoolclasstools/hindsight-log/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">hindsight-log</h1>

<p align="center">
  <img src="https://img.shields.io/github/stars/jessica0923-huischoolclasstools/hindsight-log?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/jessica0923-huischoolclasstools/hindsight-log" alt="Last commit">
  <img src="https://img.shields.io/github/issues/jessica0923-huischoolclasstools/hindsight-log" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/jessica0923-huischoolclasstools/hindsight-log" alt="Top language">
</p>

<p align="center">A Telegram bot that tracks deleted and edited messages using Telegram Business.</p>

hindsight-log connects to your Telegram Business account, keeps a copy of incoming messages, and reports back the earlier version when a message is later deleted or edited. It is written in Python and can use Redis for persistent storage and Docker for deployment.

## Table of Contents

- [What it does](#what-it-does)
  - [Limitations](#limitations)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The bot works through Telegram Business connections. When a message arrives, the bot stores its data temporarily. If that message is later deleted or edited, the bot can show the previous version to the user.

Persistent storage uses Redis, which the project describes as suitable for cloud deployments. Local state can also be kept in a directory set by `DATA_DIR`. See [docs/STORAGE.md](docs/STORAGE.md) for details.

### Limitations

- The bot can only track messages it receives while it is connected.
- Messages deleted before the bot receives them cannot be recovered.
- Some Telegram message types may not be fully supported yet. See [docs/SUPPORTED_MESSAGES.md](docs/SUPPORTED_MESSAGES.md).
- Telegram Business must be enabled for the bot.

## Features

- Saves messages so their content is available after deletion
- Sends deleted message content back to the user
- Detects edited messages
- Shows original and edited message versions
- Telegram Business integration
- Redis persistence
- Webhook support
- Docker deployment
- Deployment configuration for Railway and Render

## Quick start / Installation

### Prerequisites

- Python 3 with `pip`
- A Telegram bot token
- A Telegram Business account with the bot connected
- Redis, if you want persistent storage
- Docker, if you want to run the container image

### Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/jessica0923-huischoolclasstools/hindsight-log.git
   cd hindsight-log
   ```

2. Install the Python dependencies listed in `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

3. Create your environment file from the example and fill in the values described in [Configuration](#configuration):

   ```bash
   cp .env.example .env
   ```

For step-by-step local instructions, see [docs/LOCAL_SETUP.md](docs/LOCAL_SETUP.md).

### Docker

The repository includes a `Dockerfile`:

```bash
docker build -t hindsight-log .
docker run --env-file .env hindsight-log
```

## Usage

The main entry point is `bot.py`. After configuring your environment, start the bot with:

```bash
python bot.py
```

Once it is running, connect the bot to your Telegram Business account and send or receive messages as usual. When a tracked message is deleted or edited, the bot reports the stored version.

The list of bot commands is documented in [docs/COMMANDS.md](docs/COMMANDS.md).

### Deployment

The repository includes configuration for two hosting platforms:

| Platform | Config file |
|----------|-------------|
| Railway  | [railway.toml](railway.toml) |
| Render   | [render.yaml](render.yaml) |

Set the environment variables from the [Configuration](#configuration) section in your hosting platform's settings.

## Configuration

The project reads its settings from environment variables. The file [`.env.example`](.env.example) lists the required variables.

| Variable    | Description                                  |
|-------------|----------------------------------------------|
| `BOT_TOKEN` | Telegram bot token                           |
| `ADMIN_ID`  | Telegram user ID of the administrator        |
| `DATA_DIR`  | Directory for local state storage            |
| `REDIS_URL` | Redis connection URL                         |

Example `.env` (replace the placeholder values with your own):

```dotenv
BOT_TOKEN=your-telegram-bot-token
ADMIN_ID=123456789
DATA_DIR=./data
REDIS_URL=redis://localhost:6379/0
```

Keep `.env` out of version control. The repository's `.gitignore` is set up for this, but double-check before you commit.

Settings are loaded through [config.py](config.py).

## Project structure

<details>
<summary>Full file tree</summary>

```text
.
├── .env.example
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── config.yml
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── Dockerfile
├── FAQ.md
├── LICENSE
├── PRIVACY.md
├── README.md
├── SECURITY.md
├── SUPPORT.md
├── bot.py
├── config.py
├── docs/
│   ├── ARCHITECTURE.md
│   ├── COMMANDS.md
│   ├── LOCAL_SETUP.md
│   ├── STORAGE.md
│   ├── SUPPORTED_MESSAGES.md
│   └── TROUBLESHOOTING.md
├── railway.toml
├── render.yaml
└── requirements.txt
```

</details>

Key files:

- [bot.py](bot.py): bot entry point
- [config.py](config.py): configuration loading
- [Dockerfile](Dockerfile): container build
- [requirements.txt](requirements.txt): Python dependencies

Further documentation:

- [Architecture](docs/ARCHITECTURE.md)
- [Commands](docs/COMMANDS.md)
- [Local setup](docs/LOCAL_SETUP.md)
- [Storage](docs/STORAGE.md)
- [Supported messages](docs/SUPPORTED_MESSAGES.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [FAQ](FAQ.md)
- [Security](SECURITY.md)
- [Privacy](PRIVACY.md)
- [Support](SUPPORT.md)
- [Changelog](CHANGELOG.md)

## Development

Clone the repository and install the dependencies in a virtual environment:

```bash
git clone https://github.com/jessica0923-huischoolclasstools/hindsight-log.git
cd hindsight-log
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\activate` instead.

Run the bot against a local Redis instance or a local `DATA_DIR`, as described in [Configuration](#configuration). Check [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) if something does not start.

The project's roadmap lists automated tests, GitHub Actions CI, better error handling, better logging, and support for more message types. No test suite or CI workflow is present in the repository at this time.

## Contributing

Contributions are welcome. To work on a change:

1. Fork the repository on GitHub.
2. Create a branch for your change:

   ```bash
   git checkout -b my-change
   ```

3. Make your edits and commit them:

   ```bash
   git add .
   git commit -m "Describe your change"
   ```

4. Push the branch and open a pull request:

   ```bash
   git push origin my-change
   ```

When reporting a bug or requesting a feature, use the templates in `.github/ISSUE_TEMPLATE/`. Pull requests should follow `.github/PULL_REQUEST_TEMPLATE.md`.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

This repository is based on [nervprotect/telegram-message-tracker](https://github.com/nervprotect/telegram-message-tracker), a Telegram bot that tracks deleted and edited messages using Telegram Business. The original project's README and file tree were used as the basis for this documentation.

The commit history in this repository has been re-authored to this owner. Credit for the original design and implementation belongs to the upstream authors.
