# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-11-30

### Fixed

- **Fewer sudos that nobody typed get the reader on Ubuntu 26.04.** Since 2026-09-01,
  Ubuntu's sudo-rs (`0.2.13-0ubuntu1.2`, LP: #2153817) names the controlling terminal in
  `PAM_TTY`, and with none, whichever of stdin, stdout or stderr is a terminal. Measured on
  2026-11-30, `printf '\n' | sudo -S -k true` and a `setsid` sudo with no controlling terminal
  both passed 0.1.0's terminal check; only a closed lid stopped them. The gate now also reads
  sudo's own process (pam_exec's parent, `/proc/$PPID`). It offers the reader only when sudo
  has a controlling terminal, is in its foreground process group, and was not told to take
  the password from stdin (`-S`) or an askpass program (`-A`), or to ask nobody (`-n`). That
  also keeps the reader from a job sent to the background, and from an agent whose shell tool
  keeps your terminal and hands sudo a password with `-S` or `-A`. A process that sets out to
  reach the reader still can (README, "Threat model").

### Changed

- **The gate takes a fourth test seam, `--sudo-process-dir`**, the directory it reads sudo's
  `stat` and `cmdline` from, an argument like the others.
- **Some sudos you type now take the password only:** `sudo -S`, `-A` or `-n`; a sudo with no
  controlling terminal, such as `setsid sudo` or `su -c 'sudo …'`; and a sudo sent to the
  background. Each logs why.

### Documentation

- The README's threat model and the guide now say what `PAM_TTY` is on Ubuntu 26.04, that a
  sudo with no terminal does reach PAM and the gate, and that the gate runs as the user who ran
  sudo, not as root.
- From GNOME 51 on, GDM offers the fingerprint only for re-authentication, so
  `--greeter-password-only` matters on GNOME 50 only.
- Corrected: the released `PAM_TTY` build is `0ubuntu1.2`, not `0ubuntu1.1`; Parallel-fprint,
  one of the newer parallel modules, is GPL-3.0 and does not use `TIOCSTI`; the gnome-shell
  line numbers are Ubuntu's `50.1-0ubuntu1.5`; sudo-rs 0.2.15 no longer passes
  `PAM_DISALLOW_NULL_AUTHTOK`, which matters once the supported platform moves past 0.2.14.

## [0.1.0] - 2026-11-25

The first release: a fingerprint for `sudo` and `sudo -i` that comes only after the
password, on Ubuntu 26.04 with sudo-rs and gdm3.

### Added

- **The stanza and the gate.** `/etc/pam.d/sudo-fingerprint` checks the password first. Only
  after it fails does `fingerprint-should-offer` decide whether to offer the reader: for sudo
  or sudo-i, a local account, a real terminal and every lid open.
- **The gate fails closed.** Only its exit 0 offers the reader. A gate that skips, is missing,
  is not executable or crashes leaves the reader out.
- **Install-time checks.** Before any write, `sudo-fprint-gate.sh` checks the stanza
  statically: every control field must be one libpam knows, and every jump must land exactly
  one rule past `pam_fprintd`. It then runs the stack through the real libpam, once with a
  correct password and once with a wrong password and stand-ins for the gate and the reader.
  `--check` runs the same checks against the installed files.
- **The stock fprintd profile, refused.** The install refuses, and `--check` fails, when any
  PAM service other than `gdm-fingerprint` and this stanza runs `pam_fprintd`.
- **The early password check has no `nullok`.** An empty password never passes it, and an
  account with an empty password is left to `common-auth`.
- **The skipped auth chain must be known.** A correct password at the stanza ends the auth
  chain. The install refuses, and `--check` fails, when anything after the stanza's include in
  `sudo` or `sudo-i` holds an auth module that would then be skipped, such as `pam_faillock`.
  That covers `common-auth` and every file an `@include`, `auth include` or `auth substack`
  brings in. The same goes for an include that cannot be followed.
- **`--greeter-password-only`, opt-in.** It turns the fingerprint off at the login screen
  only, so the GNOME keyring unlocks at login.
- **The worktree guard.** The install refuses to run from a linked git worktree, or from a
  submodule inside one.
- **`--remove`.** It restores every edited file byte for byte.

[0.1.1]: https://github.com/ZviBaratz/sudo-fprint-gate/releases/tag/v0.1.1
[0.1.0]: https://github.com/ZviBaratz/sudo-fprint-gate/releases/tag/v0.1.0
