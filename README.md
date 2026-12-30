<div align="center">

**English** · [Español](README.es.md)

<img src="assets/logo.svg" width="112" alt="Logo: a watch showing a terminal prompt, with a check mark badge">

# sudo with your Apple Watch

**Approve `sudo` from your wrist, on a Mac without a Touch ID sensor.**<br>
A step-by-step guide: review the module, install it by hand, and know how to undo it.

![Guide](https://img.shields.io/badge/guide-step--by--step-0e7490) ![Tested](https://img.shields.io/badge/tested-macOS%2027%20%C2%B7%20Mac%20mini%20M4-14121f) ![License](https://img.shields.io/badge/license-MIT-15803d)

<img src="https://github.com/mostpinkest/pam-watchid/blob/docs/demo.gif?raw=true" width="640" alt="Demo by the pam-watchid author: sudo approved with an Apple Watch">

<sub>Demo by the author of <a href="https://github.com/mostpinkest/pam-watchid">pam-watchid</a>.</sub>

</div>

> [!IMPORTANT]
> **I did not write the module that makes this work.** It is [**mostpinkest/pam-watchid**](https://github.com/mostpinkest/pam-watchid), and I use it unmodified. This repository contains no module code: it is my guide — how I reviewed it, installed it by hand and can undo it. If it helps you, give the star to [the original project](https://github.com/mostpinkest/pam-watchid).

## What this is — and what it isn't

- **It is** a manual, auditable alternative to the project's quick installer: every change is a command you can read before running it.
- **It is** pinned to the exact upstream commit I reviewed, so what you build is what this guide describes.
- **It isn't** a fork, a wrapper or a new PAM module. Nothing here replaces or patches `pam-watchid`.
- **It isn't** a promise of compatibility: below is exactly what I tested, and anything beyond that follows the [original instructions](https://github.com/mostpinkest/pam-watchid#installation).

## Credits

| Project | Contribution |
|---|---|
| [Reflejo/pam-touchID](https://github.com/Reflejo/pam-touchID) (2016) | the original module, for Touch ID |
| [biscuitehh/pam-watchid](https://github.com/biscuitehh/pam-watchid) (2019) | the fork that added the Apple Watch |
| [mostpinkest/pam-watchid](https://github.com/mostpinkest/pam-watchid) | the maintained fork this guide uses |

Thanks as well to [everyone who contributed code](https://github.com/mostpinkest/pam-watchid/graphs/contributors). The module is released under the Unlicense; this guide is MIT (see [License](#license)).

## Why

macOS can approve `sudo` with Touch ID through `pam_tid.so`. With a Mac mini and a third-party keyboard there is no sensor, so I was back to typing the password every time. `pam-watchid` asks macOS for "biometrics **or companion device**", and the watch counts.

## Requirements

- An Apple Watch allowed to unlock apps and your Mac, in System Settings.
- Xcode or the Xcode Command Line Tools, up to date for your version of macOS (upstream's prerequisite; they provide `swiftc`, `make` and `git`). To install the Command Line Tools: `xcode-select --install`
- **Tested by me:** Mac mini M4 (Apple Silicon), macOS 27, module commit `ce04b062ccb70ac781a68c832f9d84bb42816718`. The build command below is for Apple Silicon; on Intel, follow the [original instructions](https://github.com/mostpinkest/pam-watchid#installation).

## Safety first

> [!CAUTION]
> You are about to change how `sudo` authenticates. Keep a second terminal open with `sudo -s` until you have tested everything: if something goes wrong, you can undo it from there. Do not close it early.

Understand what you are trusting before you install:

- **This is a third-party PAM module in the `sudo` authentication path.** A `sufficient` success approves `sudo` without your password, so the module's code matters as much as `sudo` itself. That is why this guide builds from source, pinned to one reviewed commit, instead of piping a remote installer into a shell.
- **What I found when I reviewed that commit:** a single Swift file of about 100 lines (`Sources/pam-watchid/pam_watchid.swift`). No network, no file writes, no other programs launched. If the watch cannot be used, or evaluation fails, it returns `PAM_IGNORE` and `sudo` moves on to the password; it also steps aside for `sudo -A` / `--askpass`. Re-read it yourself — the review is the point.
- **Approval is a physical action on the watch:** it asks you to double-click the side button. Treat an unlocked watch near your Mac accordingly.
- **The installed module is root-owned and read-only** (`root:wheel`, mode `444`), so your normal user cannot silently replace it.
- **Scope is `sudo` only:** not login, `su`, the lock screen or SSH.

## Install

The project has a quick installer. I prefer doing it by hand, to see each change.

**1. Get the exact version I reviewed**

```sh
git clone https://github.com/mostpinkest/pam-watchid.git
cd pam-watchid
git checkout ce04b062ccb70ac781a68c832f9d84bb42816718
```

**2. Read it.** One file: `Sources/pam-watchid/pam_watchid.swift`. Check it against the notes in [Safety first](#safety-first) before building anything.

**3. Build it, without `sudo`**

```sh
swiftc Sources/pam-watchid/pam_watchid.swift -o pam_watchid.so \
  -target arm64-apple-macosx10.15 -emit-library
```

**4. Back up your current settings**, if you have any

```sh
[ -f /etc/pam.d/sudo_local ] && cp /etc/pam.d/sudo_local ~/sudo_local.backup
cat /etc/pam.d/sudo_local 2>/dev/null
```

Look at what is already there. Do not remove other `auth` lines, and if a `pam_watchid.so` line already exists, do not add a second one. Upstream notes that the order of lines is the order of execution, and that if you are unsure where the line belongs, it goes first.

**5. Install the module**

```sh
sudo mkdir -p /usr/local/lib/pam
sudo install -o root -g wheel -m 444 pam_watchid.so /usr/local/lib/pam/pam_watchid.so.2
```

**6. Turn it on**

```sh
echo 'auth       sufficient     pam_watchid.so' | sudo tee -a /etc/pam.d/sudo_local
cat /etc/pam.d/sudo_local
```

Confirm the file contains exactly what you expect before testing — one `pam_watchid.so` line, and your previous lines untouched.

**7. Test it** (with that second root terminal still open)

```sh
sudo -k && sudo -v
```

Your watch asks you to double-click the side button. Only close the safety terminal once this works — and once you have also seen the password fallback work with the watch out of reach.

## Good to know

- `sudo_local` is the file Apple provides for this, and it survives system updates.
- With the watch out of reach, you get the usual password prompt.
- **tmux and screen**: approval may not show up there. [pam_reattach](https://github.com/fabianishere/pam_reattach) solves this for Touch ID; I have not tested it with the watch.
- Updating the module means repeating this guide with a new commit — after reviewing what changed. Do not update blindly: it is authentication code.

## Undo

Keep a root terminal open (`sudo -s`) while you undo, just like during installation.

**Option A — remove just this change** (keeps any other `sudo_local` settings):

```sh
sudo nano /etc/pam.d/sudo_local   # delete the pam_watchid.so line
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

**Option B — restore your backup**, only if you made one in step 4 and have not changed `sudo_local` since:

```sh
sudo cp ~/sudo_local.backup /etc/pam.d/sudo_local
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

Then verify you are back to the password:

```sh
sudo -k && sudo -v
```

## Where I use it

[macupdate](https://github.com/4ndymcfly/macupdate), my terminal dashboard to keep a Mac up to date, relies on this to approve updates from the watch.

## License

This guide is under the [MIT license](LICENSE). It contains no code from `pam-watchid`, which has [its own license](https://github.com/mostpinkest/pam-watchid/blob/main/LICENSE) (Unlicense).
