<div align="center">

**English** · [Español](README.es.md)

<img src="assets/logo.svg" width="120" alt="Logo: a watch with a terminal prompt">

# sudo with your Apple Watch

**A step-by-step guide to approving `sudo` from your wrist, on Macs without a Touch ID sensor.**

<img src="https://github.com/mostpinkest/pam-watchid/blob/docs/demo.gif?raw=true" width="640" alt="Demo by the pam-watchid author: sudo approved with an Apple Watch">

<sub>Demo by the author of <a href="https://github.com/mostpinkest/pam-watchid">pam-watchid</a>.</sub>

</div>

> [!IMPORTANT]
> **I did not write the module that makes this work.** It is [**mostpinkest/pam-watchid**](https://github.com/mostpinkest/pam-watchid), and I use it unmodified. What you will find here is my guide: how I reviewed it, installed it by hand and can undo it. If it helps you, give the star to [the original project](https://github.com/mostpinkest/pam-watchid).

## Credits

| Project | Contribution |
|---|---|
| [Reflejo/pam-touchID](https://github.com/Reflejo/pam-touchID) (2016) | the original module, for Touch ID |
| [biscuitehh/pam-watchid](https://github.com/biscuitehh/pam-watchid) (2019) | fork that added the Apple Watch |
| [mostpinkest/pam-watchid](https://github.com/mostpinkest/pam-watchid) | the maintained fork this guide uses, with macOS 15+ and macOS 27 support |

Thanks as well to [everyone who contributed code](https://github.com/mostpinkest/pam-watchid/graphs/contributors). The module is released under the Unlicense.

## Why

macOS can approve `sudo` with Touch ID through `pam_tid.so`. With a Mac mini and a third-party keyboard there is no sensor, so I was back to typing the password every time. `pam-watchid` asks macOS for "biometrics **or companion device**", and the watch counts.

## Before you start

- An Apple Watch allowed to unlock apps and your Mac, in System Settings.
- The Command Line Tools: `xcode-select --install`
- Tested on a Mac mini M4 with macOS 27 and module commit `ce04b06`. The build command below is for Apple Silicon; on Intel, follow the [original instructions](https://github.com/mostpinkest/pam-watchid#installation).

> [!CAUTION]
> You are about to change how `sudo` authenticates. Keep a second terminal open with `sudo -s` until you have tested it: if something goes wrong, you can undo it from there.

## Install

The project has a quick installer. I prefer doing it by hand, to see each change.

**1. Get the exact version I reviewed**

```sh
git clone https://github.com/mostpinkest/pam-watchid.git
cd pam-watchid
git checkout ce04b06
```

**2. Read it.** It is a single file of about 100 lines, `Sources/pam-watchid/pam_watchid.swift`. When I reviewed it: no network, no file writes, no other programs launched, and if the watch cannot be used, `sudo` moves on to the password.

**3. Build it, without `sudo`**

```sh
swiftc Sources/pam-watchid/pam_watchid.swift -o pam_watchid.so \
  -target arm64-apple-macosx10.15 -emit-library
```

**4. Back up your current settings**, if you have any

```sh
[ -f /etc/pam.d/sudo_local ] && cp /etc/pam.d/sudo_local ~/sudo_local.backup
```

**5. Install it and turn it on**

```sh
sudo mkdir -p /usr/local/lib/pam
sudo install -o root -g wheel -m 444 pam_watchid.so /usr/local/lib/pam/pam_watchid.so.2
echo 'auth       sufficient     pam_watchid.so' | sudo tee -a /etc/pam.d/sudo_local
```

**6. Test it**

```sh
sudo -k && sudo -v
```

Your watch asks you to double-click the side button.

## Good to know

- `sudo_local` is the file Apple provides for this, and it survives system updates.
- It only affects `sudo`: not login, `su`, the lock screen or SSH.
- With the watch out of reach, you get the usual password prompt.
- **tmux and screen**: approval may not show up there. [pam_reattach](https://github.com/fabianishere/pam_reattach) solves this for Touch ID; I have not tested it with the watch.

## Undo

Delete the `pam_watchid.so` line, then the module:

```sh
sudo nano /etc/pam.d/sudo_local
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

## Where I use it

[macupdate](https://github.com/4ndymcfly/macupdate), my terminal dashboard to keep a Mac up to date, relies on this to approve updates from the watch.

## License

This guide is under the [MIT license](LICENSE). It contains no code from `pam-watchid`, which has [its own license](https://github.com/mostpinkest/pam-watchid/blob/main/LICENSE).
