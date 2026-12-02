# s0ma for Claude

s0ma gives Claude a living model of the software you are building: what each
part is for, what it depends on, and why it is there. Answers about your
project then come from the project itself, rather than from a guess made while
reading its files. This repository is the marketplace that Claude installs the
s0ma plugin from, and nothing else.

## Install

In Claude Code, two lines:

```
/plugin marketplace add kn0w-thyself/claude-plugins
/plugin install s0ma@kn0wthyself
```

The plugin asks nothing when it is switched on. Then run `/s0ma:start`, which
installs what this computer does not have yet, after one question, and builds
a first project with you.

## Keeping it current

Two different things update here, and only one of them is ours.

**The s0ma toolchain** starts the version you have. A newer plugin brings a
newer s0ma. The line a session begins with says so, and `/s0ma:update` installs
it. `/s0ma:update` also checks by hand, and a project can hold itself on one
version when a change would be unwelcome.

**The plugin** is Claude's business, and Claude only updates marketplaces
automatically when they are Anthropic's own. To switch it on for this one:
`/plugin`, then Marketplaces, then kn0wthyself, then **Enable auto-update**.
The plugin is deliberately thin and changes rarely, so little is lost if you
leave it off.

## What this sends over the network

The plugin's launcher contacts nobody. When you install or update s0ma, uv
fetches it, the open-source Python packages it depends on, and pytest, which
`s0ma test` needs, from the Python package index your machine uses. Nothing
looks for a newer s0ma on its own.

Nothing else is sent: no analytics, no usage counts, and nothing about your
project, your files or your conversation.

This plugin's launcher and the feedback function also hold code for a hosted
channel at account.kn0wthyself.ai that this release does not offer; nothing
these pages describe turns it on.

`PRIVACY.md` in this repository sets that out in full. The policy it all sits
under is at kn0wthyself.ai/legal/privacy.

## Help

- `/s0ma:setup` in Claude, to install s0ma or repair an install
- `/s0ma:doctor` in Claude, when something is not behaving
- `/s0ma:feedback` in Claude, to tell us about it. Sending a report from s0ma
  is not available yet. Until it is, Claude points you to the public issue
  tracker, https://github.com/kn0w-thyself/s0ma/issues, where an issue is
  public.
- kn0wthyself.ai for everything else

## About this repository

Nothing here is written by hand. The plugin is generated from the s0ma
monorepo, where it is built, tested and released with the rest of s0ma;
`EXPORT-MANIFEST.json` records the commit each export came from and the
checksum of every file. If something here should change, propose it in the
monorepo and it will arrive in the next export. Questions and bug reports about
the plugin are welcome here.

Apache License 2.0. See `LICENSE`.
