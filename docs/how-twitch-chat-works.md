[Back to the README](../README.md)

# How Twitch chat works

## How Twitch chat works, step by step

Twitch chat is an [IRC](https://en.wikipedia.org/wiki/IRC) server. IRC is a text protocol
from 1988: every command is one line of text that ends with `\r\n`. A bot opens a
connection, sends a few such lines to log in and join a channel, and from then on reads
lines from Twitch and answers some of them. The steps below match the `STEP` comments in
[`twitch_chat.py`](../twitch_chat.py). Twitch's own description is in
[IRC Concepts](https://dev.twitch.tv/docs/chat/irc/) (read on 2026-11-04).

### Steps 1 to 4: connect, ask for extras, log in, join

```mermaid
sequenceDiagram
    autonumber
    participant Bot as Your bot (twitch_chat.py)
    participant Twitch as Twitch chat (irc.chat.twitch.tv)
    Bot->>Twitch: open a TCP connection to port 6697 and start TLS
    Bot->>Twitch: CAP REQ :twitch.tv/tags twitch.tv/commands
    Bot->>Twitch: PASS oauth:YOUR_TOKEN
    Bot->>Twitch: NICK echo_bot
    Twitch-->>Bot: :tmi.twitch.tv CAP * ACK :twitch.tv/tags twitch.tv/commands
    alt the token is right
        Twitch-->>Bot: :tmi.twitch.tv 001 echo_bot :Welcome, GLHF!
        Note over Twitch: then 002, 003, 004, 375, 372, 376 and GLOBALUSERSTATE
    else the token is wrong or expired
        Twitch-->>Bot: :tmi.twitch.tv NOTICE * :Login authentication failed
        Note over Twitch: hangs up
    end
    Bot->>Twitch: JOIN #35;demo
    Twitch-->>Bot: JOIN #35;demo, then 353 (who is here)
    Twitch-->>Bot: 366 echo_bot #35;demo :End of /NAMES list
    Note over Bot: connect() returns: we are in the channel
```

1. **Connect.** `socket.create_connection` opens the connection and `ssl` wraps it in TLS,
   so nobody on the way can read your token. Port 6697 is TLS; 6667 is the same chat
   without encryption (the 2019 version used that). Twitch also offers
   `wss://irc-ws.chat.twitch.tv:443` for WebSocket clients such as web pages.
2. **Ask for extras.** `CAP REQ` asks for Twitch's additions to IRC. `twitch.tv/tags`
   adds details to each message, such as the viewer's display name and user ID. Twitch only
   gives tags to bots that also ask for `twitch.tv/commands`.
3. **Log in.** `PASS` carries the token with `oauth:` in front, then `NICK` gives the
   bot's login name in lowercase. The order matters: Twitch rejects `NICK` before `PASS`.
   Success is a burst of numbered lines that starts with `001`.
4. **Join.** `JOIN #channel`. Twitch confirms with `366 … :End of /NAMES list`. For a
   channel that does not exist, Twitch says nothing at all, so the bot gives up after 15
   seconds of silence (`HANDSHAKE_TIMEOUT`) and tells you to check the name.

### Step 5: TCP is a stream, not a list of messages

`recv(4096)` returns whatever bytes have arrived: maybe half a line, maybe five lines.
Twitch's docs even warn that what the server sends "may contain a single message or
multiple messages". So the bot keeps a buffer (`LineBuffer`), cuts it at `\r\n` and only
hands out complete lines.
It cuts the bytes first and decodes each finished line afterwards, because a character
like 你 is three bytes in UTF-8 and can be split between two packets.

### Step 6: the four parts of a line

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/message-anatomy-dark.png">
    <img src="images/message-anatomy-light.png" width="860" alt="The line '@color=#1E90FF;display-name=Alice :alice!alice@alice.tmi.twitch.tv PRIVMSG #demo :look: a colon' split into four parts. 1, tags: starts with @, ends at the first space, pairs separated by ;, giving color and display-name. 2, prefix: starts with :, ends at the next space, the login is what comes before !, so alice. 3, command: PRIVMSG, which is chat; others are PING, JOIN, NOTICE, 001. 4, params: split at spaces, a colon right after a space starts the last one, which keeps its spaces and colons: '#demo' and 'look: a colon'. Below: the 2019 code, line.split(':'), got 'look'; parse_line(line).trailing gets 'look: a colon'.">
  </picture>
</p>

`parse_line()` splits a line into **tags** (only there because we asked in step 2),
**prefix** (who sent it), **command** and **params**. The rule that matters: the first
`" :"` starts the last parameter, and everything after it belongs to that parameter. That
is why you must never cut a line with `split(":")`: chat text is full of colons, and every
link has one.

Tag values cannot contain spaces or `;`, so Twitch writes them as escapes from the
[IRCv3 message tags](https://ircv3.net/specs/extensions/message-tags) spec: `\s` is a
space, `\:` is `;`, `\\` is a backslash. `unescape_tag_value()` turns them back.

### Step 7: PING and PONG

```mermaid
sequenceDiagram
    participant Twitch as Twitch chat
    participant Bot as Your bot
    Twitch-->>Bot: PING :tmi.twitch.tv
    Bot->>Twitch: PONG :tmi.twitch.tv
    Note over Twitch,Bot: no PONG? Twitch closes the connection
```

From time to time (Twitch does not say how often) Twitch checks that the bot is still
there. The bot answers `PONG` with the same text the `PING` carried. `read_message()` does
this for you and never returns a PING as a chat message. Only a line whose *command* is `PING` counts; a viewer who types
"PING :tmi.twitch.tv" in chat is just chatting.

### Step 8: sending, and the rate limit

```mermaid
sequenceDiagram
    participant Alice as alice (a viewer)
    participant Twitch as Twitch chat
    participant Bot as Your bot
    Alice->>Twitch: types "hi bot!"
    Twitch-->>Bot: @…display-name=Alice… :alice!alice@alice.tmi.twitch.tv PRIVMSG #35;demo :hi bot!
    Note over Bot: read_message() gives user "alice", text "hi bot!"
    Bot->>Twitch: PRIVMSG #35;demo :hi bot!
    Twitch-->>Alice: echo_bot: hi bot!
    Twitch-->>Bot: USERSTATE #35;demo (Twitch never sends your own message back)
```

`send_message()` sends `PRIVMSG #channel :text`. A line break in the text would end the
command and start a new one, so the bot turns line breaks into spaces first.

Twitch limits how fast a bot may talk. For a bot that is not the broadcaster, a moderator
or a VIP, the [rate limits](https://dev.twitch.tv/docs/chat/#rate-limits) are 20 messages
in any 30 seconds and 1 message per second in a channel. Go over and Twitch ignores the
bot's messages for an hour. `RateLimiter` remembers recent sends and waits before the next
one would break a rule. The numbers are in `DEFAULT_RATE_LIMITS`; if your bot is a moderator
in the channel, Twitch allows 100 per 30 seconds and you can pass your own `rate_limits`.
Twitch also drops a message that is identical to the one you sent less than 30 seconds
ago; the bot logs Twitch's `NOTICE` when that happens.

### Step 9: when the connection ends

Connections end. Twitch restarts servers and sends `RECONNECT` first, networks drop, and
when Twitch closes the connection `recv()` returns empty bytes. In all these cases
`TwitchChat` raises `ConnectionClosed`. [`main.py`](../main.py) catches it, waits 1, 2, 4, 8,
16, then 30 seconds between tries (`RECONNECT_DELAYS`), connects again and joins the channel
again. A wrong token or channel name is different: retrying will not help, so `main.py`
stops and tells you what Twitch said.

## The same bot with a ready-made package

[Issue #1](https://github.com/NatLee/twitch-echo-bot-with-python/issues/1) asked why not use
an existing IRC package. For a real bot, you should.
[`examples/irc_library_echo.py`](../examples/irc_library_echo.py) is the same echo bot on the
[`irc`](https://pypi.org/project/irc/) package, about 50 lines of logic:

```bash
pip install -r examples/requirements.txt
python -m examples.irc_library_echo
```

It reads the same `.env`. Compare it with `twitch_chat.py`: the package opens the socket,
splits lines, parses them, answers PING and reconnects (steps 1, 5, 6, 7 and 9). You still
write the Twitch parts yourself: the `oauth:` password, `CAP REQ`, `JOIN`, the
`display-name` tag and the rate limit.

This repo keeps a raw socket on purpose. It is a lesson, and the package hides exactly the
parts you came to see. The [bugs fixed in the 2019 code](code-from-2019.md#what-the-2019-version-got-wrong) were all in those
hidden parts. Once you have seen them, using a package is the right call. For a bigger bot,
also look at [TwitchIO](https://pypi.org/project/twitchio/), which speaks EventSub and the
Twitch API for you.

## Next step: EventSub, the way Twitch recommends now

IRC still works, but Twitch's [chat documentation](https://dev.twitch.tv/docs/chat/) now
recommends EventSub for reading chat and the Send Chat Message API for sending. Its
[IRC page](https://dev.twitch.tv/docs/chat/irc/) says IRC "has some limitations versus
EventSub, and is more complicated to parse". EventSub means Twitch
pushes events to you as JSON over a WebSocket. Twitch has not announced an end date for IRC
(checked 2026-11-04).

[`examples/eventsub_echo.py`](../examples/eventsub_echo.py) is the echo bot built that way,
following Twitch's [example chatbot](https://dev.twitch.tv/docs/chat/chatbot-guide/):

```mermaid
sequenceDiagram
    autonumber
    participant Bot as Your bot
    participant ID as id.twitch.tv
    participant API as api.twitch.tv/helix
    participant WS as EventSub WebSocket
    Bot->>ID: GET /oauth2/validate (who am I, which scopes?)
    Bot->>API: GET /users?login=demo (channel name to user id)
    Bot->>WS: connect wss://eventsub.wss.twitch.tv/ws
    WS-->>Bot: session_welcome (session id)
    Bot->>API: POST /eventsub/subscriptions, type channel.chat.message (within 10 s)
    WS-->>Bot: notification: alice said "hi bot!"
    Bot->>API: POST /chat/messages "hi bot!"
    WS-->>Bot: notification: echo_bot said "hi bot!" (your own message, skipped)
```

```bash
pip install -r examples/requirements.txt
python -m examples.eventsub_echo
```

What changes compared with IRC:

| | IRC (`main.py`) | EventSub (`examples/eventsub_echo.py`) |
|---|---|---|
| Scopes | `chat:read`, `chat:edit` | `user:read:chat`, `user:write:chat` |
| Reading | `PRIVMSG` lines on one socket | JSON `notification` messages on a WebSocket |
| Sending | `PRIVMSG` on the same socket | `POST /helix/chat/messages` |
| Still alive? | answer `PING` with `PONG` | expect a message every `keepalive_timeout_seconds` |
| Your own messages | never sent back to you | sent back: skip them or the bot echoes itself forever |
| Moving servers | `RECONNECT`: connect again | `session_reconnect`: connect to the new URL, the subscription moves along |

The example closes the old WebSocket before it opens the new one after `session_reconnect`.
Twitch suggests keeping both open until the new one says welcome, so a message sent in
that moment can be lost.
