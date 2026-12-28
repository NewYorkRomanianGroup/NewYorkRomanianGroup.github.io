# Automation on the Dell (set up 2026-12-28)

How the daily `data/*.json` updates run on the current Linux machine. This repo is public: never add API keys, private keys or sheet contents here.

## Layout

| What | Where |
|---|---|
| Checkout | `~/NewYorkRomanianGroup.github.io` |
| User units | `~/.config/systemd/user/nyrg-*` |
| Env file | `~/.config/nyrg/nyrg.env` |
| Python packages (Selenium, requests) | `.venv/` in the checkout (git-ignored) |
| Chrome for Testing | `~/.cache/selenium` (fetched by Selenium) |

The installed units are copies of `scripts/linux automations/`, with the repo path changed to `%h/NewYorkRomanianGroup.github.io`.

## Timers

| Timer | Time (America/Chicago) | Runs |
|---|---|---|
| `nyrg-update-all.timer` | 03:00 | Instagram, gallery, jobs, Luma |
| `nyrg-luma.timer` | 06:00 | Luma |

The other NYRG timers are installed but disabled, because update-all covers them. Lingering is on, so timers run without anyone logged in. Sleep and suspend are disabled.

## Env file

`~/.config/nyrg/nyrg.env` holds these, one per line. Quote the values, since the update script also reads the file as shell and sheet URLs contain `&`.

```
GOOGLE_API_KEY=""
NYRG_GDRIVE_FOLDER_ID=""
NYRG_JOBS_CSV_URL=""
NYRG_EXTERNAL_EVENTS_CSV_URL=""   # optional
```

## Pushing

Pushes use a deploy key with write access, so they do not depend on the desktop keyring (which was not available to git after an unattended reboot).

- Private key: `~/.ssh/nyrg_deploy` (no passphrase; never copy it into the repo)
- GitHub host keys: `~/.ssh/nyrg_known_hosts`
- Public key: added under the repository's Settings → Deploy keys

The checkout is configured with:

```bash
git config core.sshCommand "ssh -i $HOME/.ssh/nyrg_deploy -o IdentitiesOnly=yes -o BatchMode=yes -o UserKnownHostsFile=$HOME/.ssh/nyrg_known_hosts"
git remote set-url --push origin git@github.com:NewYorkRomanianGroup/NewYorkRomanianGroup.github.io.git
```

Commit name and email are set in the checkout's local git config.

## Checking and running

```bash
systemctl --user list-timers 'nyrg*'
journalctl --user -u nyrg-update-all.service -n 100 --no-pager
```

To run all updates now (this **pushes to the live site**):

```bash
systemctl --user start nyrg-update-all.service
```

The update script stashes uncommitted work while it runs and restores it afterwards. Avoid editing this checkout while it is running.

## Reboot test

`nyrg-boottest.timer` runs `~/.local/bin/nyrg-boottest.sh` once, 2 minutes after boot: the updaters on a temporary copy, a push dry run, and the other project's boot check. It does not commit or push, and disables itself afterwards. These three files live only on the Dell.

```bash
systemctl --user enable nyrg-boottest.timer   # then reboot
cat ~/nyrg-boottest.log                       # after about 6 minutes
```

## Other things to know

- The machine also runs live-vote services from another project, which share its processor. Do not stop them, and check they are not capturing before a reboot.
- After a boot with no monitor, plugging one in needed `sudo systemctl restart lightdm` to show a picture.
