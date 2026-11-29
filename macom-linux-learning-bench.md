---
title: "MacOm — an Old MacBook Reborn as a Linux Learning Bench"
author: "Walt Ludwick"
pubDate: "Sun, 29 Nov 2026 12:00:00 GMT"
description: "My retired 2018 MacBook Pro, wiped and reborn as MacOm: Omarchy Linux, a multi-agentic collaboration, with every change kept as a script."
urlPrev: "https://ludwa6.github.io/joining-the-web-of-markdown.md"
urlNext: "https://ludwa6.github.io/the-virtue-of-less-privilege.md"
feeds:
  - url: "https://ludwa6.github.io/rss.xml"
    title: "Walt Ludwick"
    type: application/rss+xml
---
# MacOm: an old MacBook reborn as a Linux learning bench

![A 2018 MacBook Pro with a Portuguese keyboard, on a wooden windowsill desk, its screen showing Omarchy's app launcher over a purple sunset wallpaper.](images/macom-2026-11-29.jpg)

My retired laptop, a 2018 MacBook Pro, has a new life. I wiped macOS off it and installed [Omarchy](https://omarchy.org/), DHH's opinionated take on Arch Linux. Now it's "MacOm": not a work machine, but a bench for learning with "Beginner's Mind" my way around the world of Linux, and all the amazing FOSS (Free & Open Source Software) products that one can run with it.

The rule on this bench: **every change is a tested script.** Wi-Fi firmware, keyboard, dictation, remote access, apps: each one lives in a numbered folder in a private GitHub repo, with a line in a change log. If i wreck the machine (and i will -count on it!), one command puts it all back. Nearly fifty changes logged so far.

A few things it took:

- **An Apple keyboard that behaves.** Omarchy's picker has no Mac variants, so Portuguese came out as PC Portuguese. I fixed it locally and [suggested a fix upstream](https://github.com/omacom/omarchy/discussions/19410).
- **Hands and eyes.** Offline dictation with [Voxtype](https://voxtype.io/) and bigger text, because RSI and tired eyes are real.
- **Remote care.** [Tailscale](https://tailscale.com/) lets my AI assistant on my main machine look after this one, read-mostly, through a separate account.
- **An agent in its own lane.** [Antigravity](https://antigravity.google/) is the agent here, and [Bram](https://github.com/judell/bram) gates its work: nothing gets changed or committed without my say-so. MacOm also turned out to be a good Linux test bed for Bram. Testing release 0.9.1 for [@judell@social.coop](https://social.coop/@judell) turned up [an Omarchy wrinkle](https://github.com/judell/bram/issues/513) worth knowing about.
- **A browser for the Markdown web.** [BonBon](https://github.com/scripting/bonBon), so i can read this site the way it's written.

**So: Why bother**, you ask? Because the best way to learn a new stack is on a machine where breaking things is cheap, my AI(s) and i can iterate and learn faster together -sharing lessons learned & code as much as possible with our FOSS co-collaborators.   Being so long accustomed to having no voice in the code that i run, this is a most empowering experience!
