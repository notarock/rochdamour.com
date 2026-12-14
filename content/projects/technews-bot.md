---
title: 'Technews Bot'
weight: 30
date: 2022-12-10
draft: false
summary: 'Read technology news sites and send articles of interest to Discord.'
params:
  image: '/projects/technews-bot/cover.png'
  preview_image: '/projects/technews-bot/example.png'
  repository: 'https://github.com/notarock/technews-bot'
  install: 'https://discord.com/oauth2/authorize?client_id=1020502388462854165'
tags:
  - Go
  - Discord
  - Chatbot
---

I missed the simplicity of RSS: subscribe to what interests you and find it all
in one place. Keeping up with tech news meant jumping between Hacker News,
Reddit, and Lobste.rs instead.

I already had a Discord server for personal projects and random notes, so I
built Technews Bot to bring the news there. It checks news sites, filters
articles to match my interests, and posts them to a channel throughout the day.

{{< center-image src="/projects/technews-bot/example.png" alt="Three Technews Bot posts in Discord, with article titles, sources, authors, and topic tags where available" caption="Articles from Lobste.rs and Hacker News collected in one Discord channel." >}}

## Configuring it in Discord

The bot is configurable through chat commands. I can list the channels and
subjects it follows, or add and remove subjects without leaving Discord.

{{< center-image src="/projects/technews-bot/status.png" alt="The !technews help command lists help, list, add, and remove commands" caption="The help command shows how to manage subjects for each channel." >}}

It brings back the part of RSS I liked: interesting reads waiting in one place.
By the time I check Discord, there’s usually a handful of articles to browse
without another round of checking news sites.
