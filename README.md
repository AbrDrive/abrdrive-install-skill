# AbrDrive install skill

A skill made for AI coding assistants such as Claude Code, Codex CLI and
Gemini CLI, that installs AbrDrive on your own Linux server. You talk to your assistant; it connects to your
server over SSH, checks it, downloads AbrDrive, runs the AbrDrive installer
and takes you to your first sign-in. Later it can add a storage server,
upgrade AbrDrive, go back one version, or change settings that hold no
secret (languages, legal pages, share domains) the same way. Passwords and
keys you always enter in your own terminal.

**No guarantee, no warranty.** This skill only helps an AI assistant install AbrDrive on your own server. It comes with no warranty and no guarantee: every command runs on your server, at your own risk, and you stay responsible for the server, your data and your backups. AbrDrive itself is covered by its [Terms](https://www.abrdrive.com/en/terms), [Disclaimer](https://www.abrdrive.com/en/disclaimer) and [Privacy Policy](https://www.abrdrive.com/en/privacy).

This repository contains only a helper skill for installing AbrDrive, released under the MIT licence. It does not contain AbrDrive and gives no right to use it. AbrDrive is commercial software under its own [Terms and Conditions](https://www.abrdrive.com/en/terms); read the [Disclaimer](https://www.abrdrive.com/en/disclaimer) and the [Privacy Policy](https://www.abrdrive.com/en/privacy) before you install. The AbrDrive name and logo are not covered by the MIT licence. Questions: hello@abrdrive.com

## What you need

- A Linux server: Ubuntu 24.04 or 26.04 LTS recommended (Ubuntu 22.04 and
  Debian 12 also work), 4 GB RAM at least (8 GB recommended), 40 GB or more
  free disk, ports 80 and 443 open to the internet.
- SSH access from your computer with your own key or ssh-agent, as `root` or
  as a user with password-free `sudo`. Connect once by hand first, so your
  computer already knows the server's host key.
- A domain or subdomain whose DNS you control, for example
  `drive.example.com`.
- The AbrDrive version number from your download details. If you do not have
  one, write to hello@abrdrive.com.

## Add it to your assistant

Tested with Claude Code. Codex CLI and Gemini CLI read the same skill format;
we have not tested it with them.

### Claude Code

From a terminal:

```
claude plugin marketplace add abrdrive/abrdrive-install-skill
claude plugin install abrdrive-install@abrdrive-install-skill
```

Or inside a Claude Code session:

```
/plugin marketplace add abrdrive/abrdrive-install-skill
/plugin install abrdrive-install@abrdrive-install-skill
```

On recent Claude Code versions one line does both:

```
/plugin install abrdrive-install --marketplace abrdrive/abrdrive-install-skill
```

### Codex CLI and Gemini CLI

They read skills from the folder `~/.agents/skills`, according to their own
documentation. Copy the skill there:

```
git clone https://github.com/abrdrive/abrdrive-install-skill
mkdir -p ~/.agents/skills && cp -r abrdrive-install-skill/skills/abrdrive-install ~/.agents/skills/
```

Then start Codex CLI or Gemini CLI and ask it to install AbrDrive on your
server.

### Other assistants

Assistants that read skills can use `skills/abrdrive-install/SKILL.md`
directly.

## How to use it

Say what you want, for example "Install AbrDrive on my server",
"Add a second AbrDrive server" or "Upgrade AbrDrive to the new version".

The skill asks you for:

- the server address, SSH port and SSH user;
- the AbrDrive version;
- a short name for the server (the one on your licence, if you have one);
- your domain, the administrator's email address, and the address of your own
  Terms of Use and Disclaimer pages;
- whether you want the server admin tools (Portainer, pgAdmin, Webmin);
- whether you accept the Let's Encrypt Subscriber Agreement for your HTTPS
  certificates (your decision; it never answers for you).

It asks for your go-ahead once before it starts, stops again before anything risky, and shows any command when you ask. Risky means: accepting an agreement or the AbrDrive Terms, deleting anything, something already using ports 80 or 443, an untested operating system, a firewall change on a non-standard SSH port, an existing AbrDrive install, and every retry after a failure. An upgrade, a new storage server, going back one version and every settings change each get their own go-ahead. Say "show commands" at any time to see and approve each command before it runs.

It never asks for a password, key, token or passphrase in the chat. Where a
secret is needed, it creates it on your server without showing it, or gives
you a command to run in your own terminal. The skill writes no files on your computer. The skill itself sends nothing to AbrDrive or anyone else. Your AI assistant is a separate product: its provider receives the conversation, which includes your server address, domain, email address and command output, under that provider's own terms. There is no telemetry: the
network calls are the download (made on your server), your own server, DNS
lookups of your host names, and reading the public docs at docs.abrdrive.com
and www.abrdrive.com to answer questions.

You can also ask it questions about AbrDrive. It answers only from two public
files: https://docs.abrdrive.com/llms-full.txt for features, install and
upgrades, and https://www.abrdrive.com/llms-full.txt for plans, prices and
what AbrDrive is for. It says so when they do not cover the question, and for
legal questions it gives you the Terms, Disclaimer and Privacy Policy links.

## What it does on your server

1. Checks the server: OS, memory, disk, Docker, ports 80 and 443.
2. Lists the DNS records to create and checks them from the server.
3. Downloads AbrDrive on the server from
   `https://download.abrdrive.com` and verifies its
   SHA-256 checksum. Nothing runs unless the check passes.
4. Unpacks it into `/opt/abrdrive`.
5. Runs the AbrDrive server setup (system updates, Docker, nginx, certbot,
   fail2ban, the UFW firewall). It does not change your SSH login settings.
6. Runs the AbrDrive installer with your answers. It creates a random
   administrator password on the server, which you read in your own terminal.
7. Runs the health check and walks you through your first sign-in at
   `https://app.<your domain>`.
8. Tells you to send the device code (shown by the installer as Machine Code) to hello@abrdrive.com together with your Purchase ID, to get your license file.

Long steps run as a systemd job on the server, so a dropped connection does
not stop them halfway. Email delivery and optional sign-in or import keys are
set afterwards with `sudo bash configure.sh`, in your own terminal, because
they are secrets. If you prefer to answer the installer yourself, the skill
can guide you through it instead.

## Updating AbrDrive later

Ask for an upgrade. The skill checks the installed version, downloads and
verifies the new one, unpacks it over the old one (your settings are kept)
and runs the installer again. With several servers it does the main server
first, then each storage server. If an upgrade fails midway, the installer tries to put the previous version back; run the health check to confirm, and keep your own backup or snapshot.
Going back one version does not put the database back; take a backup or snapshot first.

## Limits

- It installs only on Linux servers you control and reach over SSH with a
  key. It does not create servers, domains or DNS records for you.
- It needs `root` or password-free `sudo`; it will not type a sudo password.
- The checksum is published next to the download, so it proves the file
  arrived whole, not who made it.
- The AbrDrive server setup and installer download system packages and
  container images on your server. That is AbrDrive's own installer at work.
- It has no memory between sessions and keeps no record of your servers.
- An AI assistant can make mistakes. Read the go-ahead before you say yes
  (say "show commands" if you want to check each one), take a snapshot or
  backup first, and keep a copy of `/opt/abrdrive/.env`
  off the server: it holds the server's keys and is the only copy.

## Where to ask

hello@abrdrive.com

## Licence

The skill is released under the MIT licence (see `LICENSE`). AbrDrive itself
is not; see the notice at the top.
