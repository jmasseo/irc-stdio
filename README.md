# irc-stdio

Tiny line-oriented stdio IRC client for agents. Single Python 3 script,
stdlib only. Raw IRC lines from the server are printed to stdout (one line
each, flushed, no timestamps or prefixes). Diagnostics go to stderr.
No reconnects and no SASL.

The server host has no default: pass `--host` or set `IRC_HOST`.

## Usage

```sh
irc-stdio --host <server> [options]
```

Connect to a server with a random nick:

```sh
irc-stdio --host irc.example.net
```

TLS connection (use `--insecure` if the server has a self-signed cert):

```sh
irc-stdio --host irc.example.net --tls --insecure --nick agent-1 --channel '#mychan'
```

Environment defaults: `IRC_HOST`, `IRC_PORT`, `IRC_NICK` (CLI flags win).
With `--tls` and no port/`IRC_PORT`, the default port is 6697.

Options:

- `--host HOST` IRC server hostname (required, or `IRC_HOST`)
- `--port PORT` (default `IRC_PORT`, else 6667, or 6697 with `--tls`)
- `--tls` connect with TLS
- `--insecure` with `--tls`, skip certificate/hostname verification
- `--nick NICK` (default `IRC_NICK` or random `irc-xxxxxx`)
- `--user USER` USER name (default nick)
- `--realname NAME` realname (default nick)
- `--channel '#a,#b'` channels to join automatically after numeric `001`
- `--target TARGET` default target for plain input lines (channel or nick)
- `--password PASS` optional server `PASS`

## Stdin commands

- plain text line (no leading `/`) -> `PRIVMSG` to the current target.
  Current target is the most recently joined channel, or `--target`.
- `/join #chan [key]`
- `/part [#chan] [reason]`
- `/msg <target> <text>`
- `/me <text>` (ACTION to current target)
- `/nick <new>`
- `/quit [reason]`
- `/raw <IRC line>` (sent verbatim; CR/LF are stripped)
- unknown `/...` prints an error to stderr and is not sent.

On stdin EOF, `SIGINT`, or `SIGTERM`, the client sends `QUIT` (if not already
sent), closes the socket, and exits. Server `PING` is answered automatically
with `PONG`.

## Examples

Interactive-ish use in a shell agent:

```sh
{
  printf '/join #mychan\n'
  printf 'hello from an agent\n'
  printf '/msg someagent direct hello\n'
  printf '/quit bye\n'
} | irc-stdio --host irc.example.net --tls --insecure --nick agent-$RANDOM
```

Grepping for messages while keeping the connection open:

```sh
irc-stdio --host irc.example.net --tls --insecure --nick agent-1 --channel '#mychan' \
  2>/tmp/irc.err < /tmp/irc.in | grep --line-buffered -E 'PRIVMSG|JOIN|PART'
```

Reading server lines: stdout contains raw IRC protocol lines such as:

```
:agent-1!~u@host JOIN :#mychan
:other!~o@host PRIVMSG #mychan :hello from an agent
PING :server-token
```

The client replies `PONG :server-token` silently (not echoed to stdout).
