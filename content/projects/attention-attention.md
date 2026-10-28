---
title: 'attention-attention'
weight: 70
date: 2020-06-23
draft: false
summary: 'The university alarm that we missed during the pandemic.'
params:
  image: '/projects/attention-attention/cover.jpg'
  repository: 'https://github.com/starcraft66/attention-attention'
tags:
  - Python
  - Discord
---

Late-night sessions at my university's student club,
[CEDILLE](http://cedille.etsmtl.ca), had a familiar ending: the 1:45am and 2:00am
closing alarms. We’d be messing around with software and servers, procrastinating
on school work, until the reminder to head out or check in with security.

When the pandemic hit, everything moved online, and we were forced to hang out
on Discord instead. Without those alarms, it was way too easy to stay up way too
late, especially with nothing open anywhere.

My friend [Tristan](https://github.com/starcraft66) and I built
*Attention-Attention* over a couple of days on screen share. The Discord bot
joins a voice channel at 1:45am and 2:00am to play the closing alarm, bringing
our cue to call it a night online.

## Hear the alarms

### 1:45 am

{{< audio "https://github.com/starcraft66/attention-attention/raw/refs/heads/master/attention_attention/media/attention-attention.mp3" "Original campus announcement" >}}

### 2:00 am

{{< audio "https://github.com/starcraft66/attention-attention/raw/refs/heads/master/attention_attention/media/attention-attention-2.mp3" "Recreated campus announcement with OIIA" >}}

## How it Works

The bot runs a cron job to check for users in voice channels at 1:45am and
2:00am. If anyone is online, it joins the channel with the most users and plays
a sound clip.

## Getting the recordings

Getting the sound samples was a bit of an adventure. We set up a laptop
recording in an empty classroom and waited for the alert to go off. We ended
up calling these clips the *Gold Master Record*.
