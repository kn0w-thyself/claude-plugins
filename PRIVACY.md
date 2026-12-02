# What this plugin sends, and when

This is not the privacy policy; the policy is at kn0wthyself.ai/legal/privacy
and governs everything. This is the short, specific version for the one program
this plugin carries: the s0ma launcher, which finds the copy of s0ma your
computer should run, starts it, and installs the version this plugin brings
when you ask.

## The launcher talks to nobody

The launcher itself opens no connection. When s0ma is installed or updated, uv
fetches it from the Python package index, as the next section says.

This plugin's launcher and the feedback function also hold code for a hosted
channel at account.kn0wthyself.ai that this release does not offer; nothing
these pages describe turns it on.

## The one place an install reaches

s0ma is built on a handful of open-source Python packages, and `s0ma test`
runs a project's tests with pytest. While a version is being installed, uv,
the program that builds s0ma's environment, fetches s0ma itself at the version
the plugin brings, and those packages, pytest included, from the Python
package index (pypi.org, or whichever index your machine is set up to use),
exactly as it would for any other Python program. That request is uv's own: it
carries nothing about you or your project.
It happens once per installed version, and never when nothing is being
installed.

## A Python, if this machine has none s0ma supports

s0ma runs on Python 3.11, 3.12 and 3.13. If none of those is on the machine,
uv downloads one the first time `s0ma` or `s0ma-launch` runs: uv's own request,
by uv's documentation to the python-build-standalone project's releases on
github.com, unless uv is set up to use a mirror. It carries nothing about you
or your project. The Python is kept in a `python` folder inside your s0ma home
directory, used only by s0ma, and removed with that folder. The hooks and the
server never download one.

## When

- Never on its own, whatever the update setting says. A newer s0ma comes with
  a newer plugin: the line a session begins with says so, and `/s0ma:update`
  installs it. Set updates to `off` with `s0ma-launch set update off`, or set
  the environment variable `S0MA_UPDATE=off`, and s0ma never says so; you can
  still update by hand.
- When you ask: `s0ma-launch install` and `s0ma-launch update` have uv fetch
  s0ma from the package index at the moment you run them.

## What it never sends

No analytics. No usage counts. No error reports. Nothing about your project,
your files, your prompts or your conversation - not to us, not to anyone. The
launcher's other commands (`status`, `prefs`, `pin`, `unpin`, `session-hint`,
`before-edit`, `after-edit`, `run`) read local files and open no connection at
all, which is why they still work with the network unplugged. `s0ma-launch pin`
writes the version you name without checking that it exists.

## Feedback

`/s0ma:feedback` sends nothing. Sending a report from s0ma is not available
yet. Until it is, Claude points you to the public issue tracker,
https://github.com/kn0w-thyself/s0ma/issues, where an issue is public.

## Questions

kn0wthyself.ai/legal/privacy, or `/s0ma:feedback` in Claude.
