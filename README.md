# ghswitch

Switch between GitHub accounts with one command. `gh` can be logged in to several accounts, but `gh auth switch` only changes `gh`. git keeps committing with the same name and email, and keeps pushing with whatever token your credential helper cached. ghswitch switches all three together:

- gh's active account
- git's commit identity (`user.name`, `user.email`)
- the account git pushes and pulls as over HTTPS

```console
$ ghswitch work
Switched to work (octocat-corp)
gh:  octocat-corp
git: Mona Lisa <mona@example.com>
$ ghswitch
Switched to personal (octocat)
gh:  octocat
git: The Octocat <583231+octocat@users.noreply.github.com>
```

## Requirements

- [GitHub CLI](https://cli.github.com) 2.81 or newer, logged in to each account (`gh auth login` once per account)
- git and a POSIX shell (macOS, Linux)
- HTTPS remotes (see [Caveats](#caveats) for SSH)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/wizardengineer/ghswitch/main/ghswitch -o ~/.local/bin/ghswitch
chmod +x ~/.local/bin/ghswitch
```

Any directory on your `PATH` works. You can also clone the repo and symlink `ghswitch` into one.

## Set up

```sh
gh auth login    # once per account
ghswitch init
```

`init` does two things, and is safe to re-run:

1. It writes `~/.config/ghswitch/accounts` with a profile for each account gh is logged in to, using the account's GitHub no-reply email and profile name. Edit it to rename profiles or use another email:

   ```
   # <profile> <login> <email> [name]
   personal  octocat       583231+octocat@users.noreply.github.com  The Octocat
   work      octocat-corp  mona@example.com                         Mona Lisa
   ```

2. It adds this to the end of `~/.gitconfig`:

   ```ini
   [include]
   	path = ~/.config/ghswitch/gitconfig
   ```

   The block must come after any `[user]` section so it wins. If a dotfiles manager owns `~/.gitconfig`, add the block to its copy too, or the next sync drops it.

## Use

| Command | Does |
|---|---|
| `ghswitch` | Switch to the next profile; with two profiles, toggle |
| `ghswitch <profile>` | Switch to a profile, by profile name or GitHub login |
| `ghswitch list` | List profiles; `*` marks the active one |
| `ghswitch status` | Show gh's active account and git's identity in the current directory |
| `ghswitch init` | Set up, as above |

## How it works

On each switch, ghswitch runs `gh auth switch` and rewrites `~/.config/ghswitch/gitconfig`:

```ini
[user]
	name = "Mona Lisa"
	email = "mona@example.com"
[credential "https://github.com"]
	helper =
	helper = !/opt/homebrew/bin/gh auth git-credential
```

The empty `helper =` clears the credential helpers configured before it (osxkeychain, libsecret, ...) for github.com only, so git can't use a token cached for the other account. git then asks gh, which answers with the active account's token. The rest of your git config is untouched.

## Caveats

- `GH_TOKEN` or `GITHUB_TOKEN` in your environment overrides gh's active account, for gh and for git. `ghswitch status` warns when either is set.
- A repository's own `user.name` and `user.email` (`git config --local`) still win inside that repository.
- SSH remotes authenticate with your SSH key, which ghswitch doesn't change; only the commit identity switches. Use HTTPS remotes (`gh config set git_protocol https`) to switch push access too.
- Only github.com is handled, not GitHub Enterprise Server hosts.

## Uninstall

Delete the `[include]` block from `~/.gitconfig`, then remove `~/.config/ghswitch` and the script. git goes back to your previous identity and credential helper.

## License

[MIT](LICENSE)
