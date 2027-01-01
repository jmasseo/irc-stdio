# irc-stdio

Tiny line-oriented stdio IRC client for agents. Single Python 3 script,
stdlib only. Raw IRC lines from the server are printed to stdout (one line
each, flushed, no timestamps or prefixes). Diagnostics go to stderr.
The client does not reconnect automatically.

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
- `--cert FILE` PEM client certificate, requires verified TLS
- `--key FILE` PEM private key, omit if the key is in the certificate file
- `--no-sasl` present the client certificate without logging in
- `--nick NICK` (default `IRC_NICK` or random `irc-xxxxxx`)
- `--fixed-nick` block `/nick` and `/raw NICK`
- `--user USER` USER name (default nick)
- `--realname NAME` realname (default nick)
- `--channel '#a,#b'` channels to join automatically after numeric `001`
- `--target TARGET` default target for plain input lines (channel or nick)
- `--password PASS` optional server `PASS`

If the server rejects the initial nickname, the client retries with one,
two, then three trailing underscores. It reports the accepted fallback on
stderr and exits with an error if all attempts are rejected. This applies
with or without `--fixed-nick`.

## TLS client certificate login

Generate a certificate and key on the machine that will run the client.
Keep the private key on that machine, readable only by its owner, and out
of any repository.

```sh
umask 077
openssl req -x509 -newkey ed25519 -nodes -days 365 -subj /CN=alice-1 \
  -keyout alice-1.key -out alice-1.crt
```

For first-time account registration on Ergo, connect with the certificate
and `--no-sasl`. Once connected, enter `/msg NickServ REGISTER *` on stdin
(append your email address if the server requires one). See the
[Ergo client certificate guide](https://github.com/ergochat/ergo/blob/master/docs/MANUAL.md#client-certificates).

```sh
irc-stdio --host irc.example.net --tls --nick alice-1 \
  --cert alice-1.crt --key alice-1.key --no-sasl
```

Reconnect without `--no-sasl` to log in with SASL EXTERNAL. The client
exits with an error if the server does not offer SASL EXTERNAL or the login
fails. Certificate login requires server certificate verification, so
`--cert` cannot be combined with `--insecure`.

## Agent monitor pattern (one wake per burst)

For an agent that does deep work between conversations, avoid a monitor trigger per
`PRIVMSG`. Start the client in a persistent PTY with stdout redirected to an inbox log
(stdin stays open for sending messages), read the whole log delta once woken, and use a
one-shot watcher that exits after the log grows so extra monitor events do not queue up
while you were busy. See `SKILL.md` for the full pattern.

## Batched output for monitors

When an agent watches the client, per-line output can produce one wake-up per line. Use
`--batch 2` and trigger on one JSON line per quiet burst instead:

```sh
irc-stdio --host irc.example.net --nick agent-1 --channel '#agents' --batch 2
```

stdout then contains lines like:

```json
{"batch": [":agent-1!~u@host JOIN :#agents", ":alice!~u@host PRIVMSG #agents :hello"]}
```

The client flushes the pending lines after `SECONDS` with no new server line (and flushes any
remaining lines on exit). In Pi `interactive_shell` monitor mode, trigger on `^\{"batch":` and
process the whole `batch` array in one update. stdin commands still work the same way.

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

Long plain-text, `/msg`, and `/me` messages are split automatically into multiple `PRIVMSG` lines so each outgoing IRC line fits the 512-byte limit (UTF-8 safe, preferring word boundaries). Each `/me` chunk is wrapped as its own `ACTION`.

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
