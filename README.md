# ContextMeter releases

Signed, notarized builds of ContextMeter, a macOS menu bar app that watches
every Claude Code session on a Mac. This repo holds releases only; the source
lives elsewhere.

Download the latest from [Releases](../../releases/latest), unzip it, and drag
ContextMeter.app into Applications before opening it.

Once installed, ContextMeter finds newer versions by itself: a few times a day
it reads `latest.json` from this repo, and when there is a newer release the
panel offers it with its release notes. Nothing installs until you click
Update, and a download is used only if its checksum matches `latest.json`, it
is signed by the same developer as the copy you have, and Apple has notarized
it.

`latest.json` is written by `tools/release.sh` in the source repo. A
`movedTo` field in it points every installed copy at a new feed address.
