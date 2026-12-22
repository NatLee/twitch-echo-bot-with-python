<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <img src="docs/images/hero-light.png" alt="twitch-echo-bot-with-python: learn how Twitch chat works from one small file. Twitch chat at irc.chat.twitch.tv:6697 (TLS) sends PING and PRIVMSG lines; twitch_chat.py goes through 9 small steps (TLS, CAP, PASS, NICK, JOIN, cutting the byte stream at \r\n, splitting tags, prefix, command and params, answering PING with PONG, sending at most 20 messages per 30 seconds, reconnecting); the echo bot answers alice's 'hi bot!' with 'hi bot!'. Commands: python main.py, python tools/fake_twitch_server.py">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/twitch-echo-bot-with-python/actions/workflows/ci.yml"><img src="https://github.com/NatLee/twitch-echo-bot-with-python/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-blue" alt="Python 3.10 to 3.14">
  <img src="https://img.shields.io/badge/dependencies-none%20(standard%20library)-brightgreen" alt="No dependencies">
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/NatLee/twitch-echo-bot-with-python" alt="License: MIT"></a>
</p>

A Twitch chat bot that repeats every message back into the channel, built to be read. It uses a plain socket and nothing outside Python's standard library, so you can see every line that goes over the wire.

It is for anyone who wants to know what a chat library does behind the scenes before using one. No Twitch account yet? A small fake Twitch server in this repo lets you try everything on your own computer.

## What you'll learn

Read [`twitch_chat.py`](twitch_chat.py) from top to bottom, with [the lesson](docs/how-twitch-chat-works.md) next to it:

| Steps | You'll know how to |
|---|---|
| **1–4** | Connect over TLS, ask for extras, log in with a token and join a channel |
| **5** | Turn a stream of bytes into complete lines |
| **6** | Take a message apart, without breaking on colons and links |
| **7** | Answer `PING`, so Twitch doesn't hang up |
| **8** | Send messages and stay under the rate limit |
| **9** | Reconnect when the connection ends |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/message-anatomy-dark.png">
    <img src="docs/images/message-anatomy-light.png" width="780" alt="Step 6: one IRC line split into its four parts, tags, prefix, command and params. Splitting at every colon, as the 2019 code did, loses half of the message.">
  </picture>
</p>

After that, the lesson builds the same bot with [a ready-made package](docs/how-twitch-chat-works.md#the-same-bot-with-a-ready-made-package) and with [EventSub](docs/how-twitch-chat-works.md#next-step-eventsub-the-way-twitch-recommends-now), the way Twitch recommends now.

## Quick start

You need Python 3.10 or newer. There is nothing else to install, and you don't need a Twitch account.

```bash
git clone https://github.com/NatLee/twitch-echo-bot-with-python.git
cd twitch-echo-bot-with-python
python tools/fake_twitch_server.py
```

Open a second terminal in the same folder and start the bot (macOS, Linux or Git Bash; [PowerShell version](docs/running-on-twitch.md#1-try-it-without-a-twitch-account)):

```bash
TWITCH_IRC_HOST=127.0.0.1 TWITCH_IRC_PORT=6667 TWITCH_IRC_TLS=false \
TWITCH_CHANNEL=demo TWITCH_BOT_NAME=echo_bot TWITCH_OAUTH_TOKEN=oauth:anything \
python main.py
```

Now type `alice: hi bot!` in the first terminal. You are alice, a viewer; the bot answers. Type `/ping` to see the bot answer a PING, and `/reconnect` to watch it reconnect.

To use it in your own channel, [get a token and fill in `.env`](docs/running-on-twitch.md#2-get-a-token). To build your own bot, change the line marked `<- change this line` in [`main.py`](main.py).

> [!NOTE]
> Everything here was tested against the fake server and in CI, not against the real Twitch: we had no Twitch account token to test with. If something behaves differently on Twitch, please open an issue.

## Documentation

| Document | What's in it |
|---|---|
| [How Twitch chat works, step by step](docs/how-twitch-chat-works.md) | The lesson: nine steps with diagrams, then the same bot on the `irc` package and on EventSub |
| [Running the bot](docs/running-on-twitch.md) | Practice server, raw IRC output, getting a token, settings for the real Twitch |
| [Code from 2019](docs/code-from-2019.md) | Old scripts still work; the new names, and what the first version got wrong |
| [Tests and files](docs/development.md) | Running the tests, with or without Docker, and what each file is for |

## License

[MIT](./LICENSE)
