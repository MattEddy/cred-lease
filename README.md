# cred-lease

**One 1Password approval per project per day, instead of one per command.**

The 1Password CLI keeps secrets out of your files: a project lists `op://` addresses in a
`.env.tpl`, and `op run` fills them in for one command. The catch is the prompt. On a Mac,
1Password's approval lasts 10 minutes **per terminal session**, so anything that starts a fresh
shell for each command (an AI coding agent, a script runner, a remote session) asks you again and
again. Walk away from a long job and it stalls at the next prompt.

`lease` is a drop-in for `op run`, `op inject` and `op read`. The first time a project needs its
secrets, 1Password asks once, as usual. The values then sit **in memory** in a small helper for
**24 hours**, and every later command in that project gets them with no prompt, from any terminal,
agent or remote session. Nothing is ever written to disk.

## Install (macOS)

```sh
git clone https://github.com/MattEddy/cred-lease.git ~/cred-lease
mkdir -p ~/bin && ln -s ~/cred-lease/lease ~/bin/lease    # any folder on your PATH
lease status                                              # → "no open leases"
```

Needs macOS (the helper runs under `launchctl`), Python 3, and the
[1Password CLI](https://developer.1password.com/docs/cli/) with **Integrate with 1Password CLI**
turned on in the 1Password app.

If you're signed in to **more than one 1Password account**, tell `op` which one holds your vaults,
or it may look in the wrong one: `op account list`, then `export OP_ACCOUNT=<shorthand or URL>`
(in `~/.zshenv`, so scripts see it too).

## Use

| Instead of | Use |
|---|---|
| `op run --env-file=.env.tpl -- <cmd>` | `lease run --env-file=.env.tpl -- <cmd>` |
| `op inject -i <file>` | `lease inject -i <file>` |
| `op read <op://address>` | `lease read <op://address>` |

```sh
lease open      # open this folder's lease now: do it before stepping away from a long job
lease status    # what's open and until when (never shows values)
lease close     # end this folder's lease; `lease close --all` ends every one
```

In scripts other people also run, prefer `lease` and fall back to `op`, so nothing changes for
anyone who hasn't installed it:

```sh
exec $(command -v lease || echo op) run --env-file=.env.tpl -- "$@"
```

## How it works, and what it protects

- **One lease per `.env.tpl`**, keyed on the file's path **and contents**: edit the file and the
  next command opens a fresh lease. A lease never holds more than that one file's secrets.
- **Memory only.** `op run` resolves the file once and hands the values to a helper process. It
  never writes them anywhere, and it quits at **24 hours**, on `lease close`, or when the Mac
  restarts.
- **Private socket.** Commands reach the helper through a Unix socket in `~/Library/Caches/lease`
  (folder `0700`, socket `0600`), so only your user can ask.
- **Masked output.** Like `op run`, `lease run` replaces any secret a command prints with
  `<concealed by lease>`, line by line, including each line of a multi-line value such as a
  private key. `--no-masking` turns that off (for interactive tools like `psql`).
- **Safe fallback.** Anything `lease` can't handle goes to plain `op` with the same arguments, so
  a script that calls `lease` never does worse than it did with `op`.

**The honest limit:** while a lease is open, any program running as your user could ask it for
those values. That's the same exposure as 1Password's own 10-minute window, stretched to a day for
one project's secrets. If that trade isn't right for a project, don't use `lease` there, or
`lease close` when you're done.

### Optional: a shared list for one-off tools

Some tools ask for single addresses rather than a project's `.env.tpl` (an AWS
`credential_process`, a DNS script). List those in `~/.config/cred-lease/shared.env.tpl`, same
`NAME=op://…` format, and `lease read` serves them from one 24-hour "shared" lease. An address
on neither a project's lease nor this list falls back to `op read` and prompts as usual, so
**keep anything powerful (an admin key, say) off the list.**

## License

MIT, see [LICENSE](LICENSE).
