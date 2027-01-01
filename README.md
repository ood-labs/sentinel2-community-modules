# Sentinel 2 community modules

Sentinel 2 is an app for building live visuals, sound and shows by connecting parts. This is the public list of things its users
made and share: modules, whole projects, and the source of plugins. Support for a sensor or a mixer, a system somebody spent months
on, a tool nobody should have to build twice. It is run by Out Of Distribution Labs, who make Sentinel 2.

It is made for agents. Ask yours for what you need, and it looks here before it builds. The list is new, so it is short.

## Get something

Tell the agent in your Sentinel workspace what you want, or run this there:

```sh
python3 tools/hub.py find <words>
python3 tools/hub.py get <id>
```

On Windows, type `python` for `python3`. You need no account. If your workspace has no `tools/hub.py` yet, give your agent the address
of this page.

## Share something

Tell your agent "share this on the hub". It packs your work, writes the entry and shows you both. Nothing is sent before you say yes.

**When you say yes, your work and your GitHub name are public at once**, in your own copy of this repository on GitHub. It is listed
here after one of us has looked at it. You need a free GitHub account.

What you share stays yours, under the license you choose. By sharing it you say that it is yours to share, and that we may keep a
copy here and people may use it under that license.

## What we take

- **Work that saves someone real effort**, that runs, and that is yours to give. Name what you built on.
- **What you tried it with.** Name the gear and the system. If you could not try it, say that.
- **No compiled plugins.** WebAssembly modules are fine. A native plugin is shared as source.
- **No model, codec or file whose license does not let you pass it on.** Say in the setup where a person gets it.
- **200 MB at most.**

We look at each thing before we list it. That is not a promise that it is safe or works. Sentinel lets a module reach only what it asks
for, and your agent tells you what that is. A source you build yourself can do whatever any program can.

To have something taken down, or to report something harmful, open an issue. [AGENTS.md](AGENTS.md) has the format.

The list and its tool are under the [MIT license](LICENSE). Each thing on the list has its own.
