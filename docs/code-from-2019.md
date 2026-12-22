[Back to the README](../README.md)

# Code from 2019

Scripts written for the 2019 version still work, unchanged:

```python
from twitchSocket import twitchSocket

ts = twitchSocket(channelName="your_channel", botName="your_bot", botAuth="oauth:...")
while True:
    username, message = ts.getMsg()
    ts.sendMsg(message)
```

`twitchSocket` now runs on `twitch_chat.TwitchChat` and prints a `DeprecationWarning`
pointing there. It stays until at least 2027-11-04; [`twitchSocket.py`](../twitchSocket.py)
says what to check before removing it. The new names:

| 2019 | now |
|---|---|
| `twitchSocket(channelName=, botName=, botAuth=)` | `TwitchChat(channel=, nick=, token=)`, then `connect()` |
| `getMsg()` returns `(username, message)` | `read_message()` returns a `ChatMessage` (`.user`, `.text`, `.display_name`, `.tags`) |
| `sendMsg(message)` | `send_message(text)` |

## What the 2019 version got wrong

All of these were reproduced against the fake server before the rewrite, and each has a
test now.

- **It crashed within minutes.** A PING made `getMsg()` return `(None, None)`, and
  `sendMsg(None)` then raised `TypeError`, which the loop did not catch.
- **Colons cut messages short.** `split(":")` turned `look at this: https://example.com`
  into `look at this`.
- **Two lines in one packet lost the second.** One `recv()` was treated as one line. When a
  PING and a chat line arrived together, the bot reported a viewer called `tmi.twitch.tv`
  and echoed IRC protocol text.
- **A character split between packets crashed it.** Decoding each `recv()` on its own
  failed on half a 你, and the error handler then failed too.
- **It never noticed a closed connection.** `recv()` returned empty bytes forever and the
  loop spun at full CPU. A wrong token or a misspelled channel hung the constructor.
- **It sent the token in plain text** to the old host `irc.twitch.tv:6667`, and the token
  lived in `main.py`, one `git commit` away from being public.
- **It answered PONG to chat text** that contained `PING :tmi.twitch.tv`, always with a
  hard-coded reply.
- **No rate limit**, so a busy chat could get the bot ignored for an hour.
