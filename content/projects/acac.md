---
title: 'a_c_a_c'
date: 2026-02-01
draft: false
weight: 10
featured: true
summary: 'I built a Twitch bot in Go that learns how people talk in a channel and occasionally joins in.'
params:
  image: '/projects/acac/artwork.png'
  repository: 'https://github.com/notarock/a_c_a_c'
tags:
  - Go
  - Twitch
  - Chatbot
---

A bot like BinyotBot or a_n_i_v can sound exactly like everyone else in
Twitch chat right up until the last word.
I wanted one of my own, so I wrote `a_c_a_c`. The name stands for “a cheap
aniv clone.”

{{< acac-preview >}}

## How it works

The bot builds a reply one word at a time. It uses a Markov chain to
keep track of which words tend to follow the one it just picked.

Say someone writes “I can’t beat this boss” and someone else asks
“Who ordered this pizza?” When the bot gets to “this”, it can follow
it with either “boss” or “pizza”. That’s how you might end up with
“I can’t beat this pizza.”

I keep incoming messages and the bot’s replies in separate text files.
That way I can see what the bot said without feeding its own replies
back into the chain. Of course, people in chat sometimes copy the bot
word for word. I added `IGNORE_PARROTS` to skip messages that match
its last reply.

## Configuration and Flexibility

One of the goals with `a_c_a_c` was to make it flexible enough to work across different channels with different behaviors. The bot uses a YAML configuration file that lets you customize settings per channel:

- **Message frequency**: How many messages to read before responding
- **Bot filtering**: Each channel can ignore specific bots to avoid learning from other automated accounts

There's also a global list of bot usernames that are ignored across all channels by default.

## The Fun Part

The real magic happens when the bot generates something unexpectedly coherent or hilarious. Because Markov chains work by probabilistically choosing the next word based on what it has seen before, the results can range from completely nonsensical to surprisingly... "insightful".

{{< center-image src="/projects/acac/acac_example.png" alt="Example of a_c_a_c generating a message in Twitch chat" caption="An example of the bot responding in Twitch chat." >}}

Sometimes it mirrors the vibe of the chat perfectly, other times it creates bizarre combinations that make everyone laugh.

## Wrapping Up

Building `a_c_a_c` was a fun dive into natural language processing (in a very loose sense of the term) and Twitch IRC bot development. It's rewarding to see the bot learn and adapt to different chat cultures, and the occasional gems it produces make it all worthwhile.

If you're interested in running your own instance or just want to explore how it works, check out the [GitHub repository](https://github.com/notarock/a_c_a_c). And if you want to see it in action, feel free to request it for your channel!

## Hosting and Community

You can run the bot yourself with Docker or a release binary from [GitHub](https://github.com/notarock/a_c_a_c/releases). I also host an instance and can add channels on request. To have
`a_c_a_c` join your Twitch chat, [open a hosting request on GitHub](https://github.com/notarock/a_c_a_c/issues/new).

You can also [join the Discord server](https://discord.gg/YjNAs9k9b8) for hosting
requests and to share funny generated messages.
