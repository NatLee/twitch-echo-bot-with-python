[Back to the README](../README.md)

# Running the bot

You need Python 3.10 or newer. The bot itself installs nothing.

```bash
git clone https://github.com/NatLee/twitch-echo-bot-with-python.git
cd twitch-echo-bot-with-python
```

## 1. Try it without a Twitch account

Open two terminals in the repo folder. In the first one, start the fake Twitch chat:

```bash
python tools/fake_twitch_server.py
```

In the second one, start the bot and point it at the fake server. The fake server takes any
token that starts with `oauth:`.

```bash
# macOS / Linux / Git Bash
TWITCH_IRC_HOST=127.0.0.1 TWITCH_IRC_PORT=6667 TWITCH_IRC_TLS=false \
TWITCH_CHANNEL=demo TWITCH_BOT_NAME=echo_bot TWITCH_OAUTH_TOKEN=oauth:anything \
python main.py
```

```powershell
# Windows PowerShell
$env:TWITCH_IRC_HOST="127.0.0.1"; $env:TWITCH_IRC_PORT="6667"; $env:TWITCH_IRC_TLS="false"
$env:TWITCH_CHANNEL="demo"; $env:TWITCH_BOT_NAME="echo_bot"; $env:TWITCH_OAUTH_TOKEN="oauth:anything"
python main.py
```

Now type `alice: hi bot!` in the first terminal. You are alice, a viewer; the bot answers.
Type `/ping` to see the bot answer a PING, and `/reconnect` to watch it reconnect.

<p align="center">
  <img src="images/terminal-demo.png" width="860" alt="Two terminals from a practice run on 2026-11-04, against the fake server and not the real Twitch. Terminal 1, the fake server: the bot logs in as echo_bot and joins #demo; alice says 'hi bot!' and the bot sends it back; the server sends PING and the bot answers PONG :tmi.twitch.tv; Bob says a Chinese sentence with colons and a URL, and the bot sends it back unchanged. Terminal 2, the bot: connecting to 127.0.0.1:6667 (plain text), joined #demo as echo_bot, then each message and its echo.">
</p>

Add `--debug` to see every raw IRC line the bot sends (`>`) and receives (`<`). The token
is never printed. From a second practice run (the final `bye` left out):

```text
23:17:07 INFO    connecting to 127.0.0.1:6667 (plain text)
23:17:07 DEBUG   > CAP REQ :twitch.tv/tags twitch.tv/commands
23:17:07 DEBUG   > PASS ***
23:17:07 DEBUG   > NICK echo_bot
23:17:07 DEBUG   < :tmi.twitch.tv CAP * ACK :twitch.tv/tags twitch.tv/commands
23:17:07 DEBUG   < :tmi.twitch.tv 001 echo_bot :Welcome, GLHF!
23:17:07 DEBUG   > JOIN #demo
(… 7 lines left out: 002 to 376 and GLOBALUSERSTATE …)
23:17:08 DEBUG   < :echo_bot!echo_bot@echo_bot.tmi.twitch.tv JOIN #demo
23:17:08 DEBUG   < :echo_bot.tmi.twitch.tv 353 echo_bot = #demo :echo_bot
23:17:08 DEBUG   < :echo_bot.tmi.twitch.tv 366 echo_bot #demo :End of /NAMES list
23:17:08 INFO    joined #demo as echo_bot
23:17:08 DEBUG   < @badge-info=;badges=;color=;display-name=echo_bot;emote-sets=0;mod=0;subscriber=0;user-type= :tmi.twitch.tv USERSTATE #demo
23:17:08 DEBUG   < @room-id=1000;slow=0 :tmi.twitch.tv ROOMSTATE #demo
23:17:08 DEBUG   < @badge-info=;badges=;color=#1E90FF;display-name=Alice;emotes=;first-msg=0;flags=;id=00000000-0000-0000-0000-000000000001;mod=0;room-id=1000;subscriber=0;tmi-sent-ts=1793747827973;turbo=0;user-id=2510;user-type= :alice!alice@alice.tmi.twitch.tv PRIVMSG #demo :hi bot!
#demo Alice: hi bot!
23:17:08 DEBUG   > PRIVMSG #demo :hi bot!
#demo echo_bot (bot): hi bot!
23:17:08 DEBUG   < @badge-info=;badges=;color=;display-name=echo_bot;emote-sets=0;mod=0;subscriber=0;user-type= :tmi.twitch.tv USERSTATE #demo
23:17:08 DEBUG   < PING :tmi.twitch.tv
23:17:08 DEBUG   > PONG :tmi.twitch.tv
```

## 2. Get a token

Twitch chat needs a **user access token** for the bot's account. For this bot it needs two
scopes (permissions): `chat:read` to read chat and `chat:edit` to send messages. If you also
want to try the [EventSub example](how-twitch-chat-works.md#next-step-eventsub-the-way-twitch-recommends-now), add
`user:read:chat` and `user:write:chat`.

One way that uses only Twitch's own tools:

1. Log in to the [Twitch Developer Console](https://dev.twitch.tv/console/apps) with the bot
   account and register an application. Set the OAuth Redirect URL to
   `http://localhost:3000`. Note the Client ID and create a Client Secret.
2. Install the [Twitch CLI](https://dev.twitch.tv/docs/cli/) and give it the two values:
   `twitch configure`.
3. Ask for a token. A browser window opens; log in as the bot and allow access.

   ```bash
   twitch token -u -s 'chat:read chat:edit user:read:chat user:write:chat'
   ```

The command prints a User Access Token. That is what goes in `TWITCH_OAUTH_TOKEN`; the
`oauth:` in front is optional. User tokens expire, so run the command again when the bot
reports `Login authentication failed`.

Treat the token like a password. Anyone who has it can chat as your bot.

## 3. Run it on Twitch

Copy the settings template and fill it in:

```bash
cp .env.example .env
```

```ini
TWITCH_CHANNEL=your_channel        # the channel to join, without #
TWITCH_BOT_NAME=your_bot_account   # the account the token belongs to
TWITCH_OAUTH_TOKEN=...             # from step 2
```

`.env` is in `.gitignore`, so git will not pick it up. Settings already set in your shell
win over the file. Then:

```bash
python main.py
```

The bot connects to `irc.chat.twitch.tv:6697` with TLS, joins your channel and repeats
whatever people say. Stop it with Ctrl+C. To build your own bot, change the line marked
`<- change this line` in [`main.py`](../main.py).

> [!NOTE]
> Everything in this repo was tested against the fake server and in CI, not against the real
> Twitch: we had no Twitch account token to test with. The fake server answers with the
> lines Twitch's documentation shows, but it is not Twitch. If something behaves differently
> on Twitch, please open an issue.
