---
title: "Praline — WordPress Joins the Markdown Web"
author: "Walt Ludwick"
pubDate: "Thu, 24 Dec 2026 12:00:00 GMT"
description: "Jonathan Desrosiers' Praline plugin lets any WordPress site serve its posts as Markdown for Dave Winer's BonBon browser. Notes on the WP Tavern interview, and why this blog already speaks Markdown."
urlPrev: "https://ludwa6.github.io/notion-to-grist.md"
feeds:
  - url: "https://ludwa6.github.io/rss.xml"
    title: "Walt Ludwick"
    type: application/rss+xml
---
# Praline: WordPress Joins the Markdown Web

*A new plugin lets any WordPress site serve its posts as Markdown, for Dave Winer's BonBon browser*

Just listened to the WP Tavern Jukebox podcast, [episode #247](https://wptavern.com/podcast/247-jonathan-desrosiers-and-dave-winer-on-reclaiming-the-writers-web-wordpress-and-the-markdown-revolution/), in which Nathan Wrigley talks with Jonathan Desrosiers and Dave Winer about "Reclaiming the Writer's Web". The occasion is Jonathan's new plugin, [Praline](https://github.com/desrosj/praline), and the "web of Markdown" that Dave has been championing with his [BonBon](https://github.com/scripting/bonBon) browser.

The idea, if i understand it right: the web started as a simple way to share text, and Markdown is about the simplest way there is to write text with a bit of structure. So let writers publish Markdown, let readers fetch it, and let the reader decide how it looks. It shouldn't matter whether you wrote it in WordPress, a text editor or something else. BonBon is the reader; it asks a site "have you got this in Markdown?" and shows what comes back.

Praline is the WordPress half of that deal. You activate it and carry on writing exactly as before. When BonBon asks for a post, Praline sends it to a `.md` version of the same post; an ordinary browser still gets the usual HTML. It adds the extras BonBon knows what to do with, too: date, description and featured image up top, ◀ ▶ arrows from one post to the next, a table of contents for the whole site, and search. Jonathan was clear that he built it as middleware, not as a new way to write: the WordPress editor already takes Markdown, if you paste it in. And Dave points out a second road that needs no plugin at all: his [source namespace](https://source.scripting.com/) lets a site carry the Markdown text right inside its RSS feed, which BonBon can subscribe to.

What i like most is the attitude: "Have it your way," i would say (with apologies to Burger King :-). As Jonathan put it, WordPress doesn't have to add support for this; that's the beauty of plugins: whoever it resonates with can opt in, whether that's 50 sites or 10 million.

Naturally i wondered about my own blogs. This one, as it happens, is on the Markdown web already. I write every post as Markdown in my notes, and a little script of mine publishes each one twice, as `.html` for browsers and as `.md` for anything that wants the text itself (for this post, just swap the `.html` at the end of the address for `.md`). The Markdown you get is the very text i wrote, not a translation of the web page.

That's one small difference with Praline, by the way, and it's no criticism: Praline makes its Markdown from the published HTML, because that's what a WordPress site has. For the millions of people writing in WordPress, it's exactly the right trick.

My farming blog, [ReFarmer.blog](https://refarmer.blog), is on WordPress.com, so of course i looked into installing Praline there.... But it's on a plan that doesn't allow plugins, and i can't justify an upgrade just for this. Not yet, anyway; BonBon's readership is still small, as Dave himself says. But if it grows the way he hopes, i'd like my farm writing to be readable there too.

Meanwhile, hats off to Jonathan for building it, and to Dave for keeping at the open web all these years. Looking forward to seeing who turns up on the Markdown web next!
