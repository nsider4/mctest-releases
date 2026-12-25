# mctest

mctest tests Minecraft plugins on real servers: it starts Paper or Folia servers for the versions you support,
joins bots, runs your tests and reports what broke, with pictures and clips when you want them. It runs on your
computer or on your own GitHub Actions; your plugin, tests and results never leave them.

This repo only holds the downloads. Each [release](https://github.com/nsider4/mctest-releases/releases) is one
mctest version with its `.tar.gz` and a `.sha256` to check it against.

## Install

You need Java 21 or newer. mctest fetches everything else (server jars, older Javas for old versions, Node for the
bots) itself, each checked against a pinned checksum.

macOS and Linux:

```sh
curl -fLO https://github.com/nsider4/mctest-releases/releases/download/v0.6.0/mctest-0.6.0.tar.gz
curl -fLO https://github.com/nsider4/mctest-releases/releases/download/v0.6.0/mctest-0.6.0.tar.gz.sha256
shasum -a 256 -c mctest-0.6.0.tar.gz.sha256      # Linux: sha256sum -c
tar -xzf mctest-0.6.0.tar.gz                      # makes mctest/
./mctest/mctest license activate                  # asks for your license key
```

Windows (PowerShell): download the same two files, compare `Get-FileHash mctest-0.6.0.tar.gz` with the `.sha256`,
then `tar -xzf mctest-0.6.0.tar.gz` and `mctest\mctest.cmd license activate`.

Put the `mctest` folder on your PATH, then in your plugin's folder: `mctest init`, `mctest run`, or `mctest dashboard`.

## Your license

- `mctest license activate` registers this computer and keeps a license file in `~/.mctest/license/`, readable only
  by you. A license works on 3 computers and 5 GitHub repos.
- mctest checks the file without the internet and renews it online about once a week, so it keeps working offline
  for up to 7 days.
- `mctest license status` shows the license; `mctest license deactivate` frees this computer's place.
- The license check sends only the key and a computer id (a hash that can't be traced back to the computer).
  Nothing about your plugins, tests or results.

## On GitHub Actions

In your plugin's repo, `mctest init-ci` writes `.github/workflows/mctest.yml`, which installs mctest with
[nsider4/mctest-action](https://github.com/nsider4/mctest-action). Add your license key as the `MCTEST_LICENSE`
secret (`gh secret set MCTEST_LICENSE`); GitHub keeps it encrypted and never shows it, even on a public repo. Runs use
your repo's Actions minutes.
