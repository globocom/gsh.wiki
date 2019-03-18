# How install using homebrew?

GSH CLI can be installed using HomeBrew. To make this, use gsh tap as follows:

```
$ brew tap globocom/gsh
```

After this, install gsh cli:

```
$ brew install gsh
Updating Homebrew...
==> Auto-updated Homebrew!
Updated 3 taps (homebrew/core, homebrew/cask and globocom/gsh).

==> Installing gsh from globocom/gsh
==> Downloading https://github.com/globocom/gsh/releases/download/v0.1/gsh-cli-darwin-amd64
Already downloaded: /Users/manoel.junior/Library/Caches/Homebrew/downloads/99b37a05855c25dfb0738627e72d94d6b56b574a589e51313d1de6946a60f303--gsh-cli-darwin-amd64
==> mv /usr/local/Cellar/gsh/0.1.0/bin/gsh-cli-darwin-amd64 /usr/local/Cellar/gsh/0.1.0/bin/gsh
🍺  /usr/local/Cellar/gsh/0.1.0: 3 files, 14.5MB, built in 5 seconds
```

You can check for GSH CLI installation running `gsh help`:

```
$ gsh help
Using config file: ~/.gshc/config.yaml


gshc is a CLI to use GSH.

GSH is an OpenID Connect-compatible authentication system
for OpenSSH servers. gshc uses certificate based authentication
on OpenSSH remote systems.

Usage:
  gshc [command]

Available Commands:
  help          Help about any command
  host-connect  Opens a remote shell inside host, using SSH certificates
  login         Initiates a new gsh session for a user
  target-add    Adds a new entry to the list of available targets
  target-list   Displays the list of targets, marking the current
  target-remove Remove a target from target-list (gsh api)
  target-set    Change current target (gsh api)

Flags:
      --config string   config file (default is $HOME/.gshc/config.yaml)
  -h, --help            help for gshc
  -t, --toggle          Help message for toggle

Use "gshc [command] --help" for more information about a command.
```

To configure GSH CLI, you need add your targets.

```
gsh target-add prod https://gsh-api.example.org
```