---
title: "Backup Notion db (proprietary) to Grist (FOSS)"
author: "Walt Ludwick"
pubDate: "Tue, 08 Dec 2026 12:00:00 GMT"
description: "A weekly owned backup of our Notion application records, restorable as a working FOSS Grist app"
urlPrev: "https://ludwa6.github.io/no-pain-no-brain.md"
urlNext: "https://ludwa6.github.io/praline-markdown-web.md"
feeds:
  - url: "https://ludwa6.github.io/rss.xml"
    title: "Walt Ludwick"
    type: application/rss+xml
---
# Backup Notion db (proprietary) to Grist (FOSS)

![grist-sample-overview](images/grist-sample-overview.png)

***or: how to "Own the Context" built using rented intelligence.***

Notion is a wonderful platform for developing data-based applications for a workgroup of any size to share knowledge in a very intuitive & agile way -all the more so, since it has integrated AI features into the product as an optional extra, while implementing affordances for integrating your own choice of outside AI.

Yet: The product strategy defined by CEO Ivan Zhao as "Rent the intelligence. Own the context." rings hollow to me, so long as essential data resides in a cloud service with limited portability. Even given Desktop & Mobile apps that sync automatically -free, but proprietary- and given the ability to export in standard formats- Markdown + CSV, or JSON  via API- such exports are by their nature limited (e.g. relations expressed as named links fail, unless you map them to Notion IDs, and formulae don't export: just the generated values). 

So: Claude & i went on little Github trawl for Free & Open Source Software products that could solve the problem, and we found one in the form of [Grist- "a modern relational spreadsheet. It combines the flexibility of a spreadsheet with the robustness of a database."]()  Claude set up a weekly job that snapshots our application's records from Notion's API into a git repo on my MacMini, and one command rebuilds that snapshot as a working Grist app, served on my tailnet. This contains data from colleagues that i cannot share here, but see the image above for a representative snapshot of sample data from the Grist repo.

A few caveats: while every row and link survived, because the backup kept Notion's IDs (only possible using JSON export pulled via API; .md+csv export pulls not IDs, but names), having 2-way links navigable in Grist requires a bit of scripting.  Moreover: deploying this into an organisation of people with logins, levels of privilege, filtered views for different use cases, etc... Notion does all this with the sort of elegance that would take considerable development on top of Grist.

Nonetheless: Grist makes it possible... And if all you want is to "Own Your Context" in a form that is easily navigable and portable, should you ever want or need to migrate away from Notion, this is already a done deal.
