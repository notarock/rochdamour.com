---
title: 'Pianoter'
weight: 50
date: 2026-03-20
draft: false
summary: 'A full-stack web app for tracking piano practice sessions and managing your repertoire.'
params:
  image: '/projects/pianoter/cover.png'
  preview_image: '/projects/pianoter/screenshot-3.png'
  repository: 'https://github.com/notarock/pianoter'
  live: 'https://pianoter.notarock.lol/login'
  slop: 75
tags:
  - Go
  - React
  - TypeScript
  - Music
---

Pick up a new piece, work on it for a few weeks, then set it aside. It’s easy to
forget it ever existed. Your repertoire becomes a graveyard of half-learned
pieces you swear you’ll come back to eventually.

I built Pianoter to keep track of what I’m learning, where I left off, and what
I should revisit. It keeps each piece’s status, learning stages, and practice
history together, rather than trying to fit piano practice into a spreadsheet
or a general task manager.

{{< center-image src="/projects/pianoter/screenshot-3.png" alt="Pianoter repertoire list showing pieces, their statuses, and when they were last played" caption="The repertoire view keeps each piece, its current status, and its last-played date together." >}}

## How It Works

The core concept is built around **piece statuses**. Every piece in your library lives in one of a few states: it might be sitting on your wishlist, actively being learned, polished and ready to perform, or shelved for later. Moving a piece through these states is how you track progress over time.

Beyond statuses, pieces also have **learning stages**, from playing hands separately all the way to performance-ready. A piece can be “active” while you’re still practicing hands separately. Keeping track of that helps when you return after a break.

The dashboard ties everything together. At a glance, you can see how many pieces you're currently working on and, more usefully, a set of "to revisit" tables: pieces you haven't touched in 7, 14, 30, or 60 days. It's a gentle nudge to go back to something before muscle memory fully evaporates.

{{< center-image src="/projects/pianoter/cover.png" alt="Pianoter dashboard showing repertoire overview and revisit reminders" caption="The dashboard highlights pieces that are due for another practice session." >}}


## Tracking Practice Sessions

Each piece has a practice log where you can record sessions with notes and a self-assessed performance level. Over time, this builds a timeline showing how long you spent in each learning stage, which turns out to be oddly satisfying to look back on.

It's a small thing, but having a record of the journey from "stumbling through hands separate" to "this actually sounds decent" is genuinely motivating.

{{< center-image src="/projects/pianoter/screenshot-2.png" alt="Pianoter piece detail view showing learning stages and practice log" caption="Each piece has its own learning stages and practice history." >}}

## The Stack

The backend is written in Go using the Chi router, backed by MariaDB with Goose handling database migrations. Authentication is JWT-based. The frontend is React with TypeScript, using Mantine for the UI components and i18next for internationalization. The app supports both English and French out of the box.

The whole thing is packaged with Docker Compose, so spinning up a local instance is just a `make dev` away.

## Wrapping Up

Pianoter scratches a very specific itch, but it's been a useful exercise in building a full-stack application from scratch with a real use case in mind. It's not trying to be a general-purpose practice tracker. It's opinionated about how learning a piece works, and that's kind of the point.

If you're a pianist tired of losing track of your repertoire, [try my instance](https://pianoter.notarock.lol/login) or check out the [GitHub repository](https://github.com/notarock/pianoter).
