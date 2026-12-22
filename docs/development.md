[Back to the README](../README.md)

# Tests and files

## Tests

The tests start a fake Twitch server on a free local port and never touch the real Twitch.
They cover each step of [the lesson](how-twitch-chat-works.md), the [2019 bugs](code-from-2019.md#what-the-2019-version-got-wrong), the old `twitchSocket` calls, `main.py`
as a real process, and both examples (the EventSub one against fakes of the Twitch API and
EventSub WebSocket).

```bash
pip install -r requirements-dev.txt
pytest
ruff check .
```

No Python on your machine? Docker works too:

```bash
docker run --rm -v "$PWD:/src:ro" python:3.12-slim sh -c \
  'cp -r /src /w && cd /w && pip install -q -r requirements-dev.txt && pytest'
```

GitHub Actions runs the same on Python 3.10 to 3.14 for every push and pull request.

## Files

| File | What it is |
|---|---|
| [`twitch_chat.py`](../twitch_chat.py) | the lesson: the IRC client in 9 steps, standard library only |
| [`main.py`](../main.py) | the echo bot: settings, the echo loop, reconnecting |
| [`config.py`](../config.py) | reads settings from the environment and `.env` |
| [`.env.example`](../.env.example) | template for your `.env` |
| [`tools/fake_twitch_server.py`](../tools/fake_twitch_server.py) | the fake Twitch chat, for practice and tests |
| [`examples/`](../examples/) | the same bot on the `irc` package, and on EventSub |
| [`twitchSocket.py`](../twitchSocket.py) | the 2019 names, kept so old scripts keep working |
| [`tests/`](../tests/) | pytest tests |
| [`docs/images/src/`](images/src/) | HTML sources of the pictures in the README and the docs |
