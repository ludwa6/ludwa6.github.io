---
title: "Joining the Web of Markdown"
author: "Walt Ludwick"
pubDate: "Sun, 29 Nov 2026 12:00:00 GMT"
description: "Dave Winer and Andrew Shell posted this weekend about feeds and the Web of Markdown; my little site turns out to fit both."
urlPrev: "https://ludwa6.github.io/this-site-now-fediverse-enabled.md"
urlNext: "https://ludwa6.github.io/the-virtue-of-less-privilege.md"
feeds:
  - url: "https://ludwa6.github.io/rss.xml"
    title: "Walt Ludwick"
    type: application/rss+xml
---
# Joining the Web of Markdown

Dave Winer [posted yesterday](http://scripting.com/2026/11/28/155455.html) about a new piece of the Web of Markdown: [mdFeedRead](https://github.com/scripting/bonBon/tree/main/utils/mdFeedRead). It turns any RSS feed that carries its posts in Markdown into a home page you can read in [BonBon](https://github.com/scripting/bonBon), his browser for that web. He says this web will be ["locked open, like podcasting"](http://scripting.com/2026/11/28.html#a153950).  Go Dave!

Meanwhile: Andrew Shell posted [his advice](https://andrewshell.org/2026/11/11ty-starter-for-the-web-of-markdown/) for anyone who wants their site to be part of it: publish every page twice, as HTML and as Markdown, linked so that each browser can find the version it reads. A day earlier he had shown [his own Markdown browser reading feeds](https://andrewshell.org/2026/11/markdown-feed-browser/), with the feeds listed in the page's front matter, since a Markdown file has no `<head>` to put them in.

Good news for me: this little site already does all that. i write in Obsidian, and a small script publishes each note both ways, plus a feed with the Markdown inside. So here's [the whole site as a Markdown home page](https://feedread.bonbonweb.org/?url=https://ludwa6.github.io/rss.xml), courtesy of Dave's new app, and here's [this post in Markdown](https://ludwa6.github.io/joining-the-web-of-markdown.md).

Trying it turned up two small bugs in my script: a title placeholder showing through, and every title printed twice. Both are fixed now. That's kinda the point:  the more readers there are, the faster the rough edges show up.  "Given enough eyeballs," per what ESR famously dubbed Linus' Law, "all bugs are shallow."  The extension i would add (let's call it "Dave's Law," to give credit where due) is: ***This implies as many different browsers and interoperable formats as we may care to create.***

What i like best: nobody had to ask anybody's permission. Dave builds a reader, Andrew writes up a recommendation, and a farmer can check his own site against both on a Sunday morning.  How cool is that?
