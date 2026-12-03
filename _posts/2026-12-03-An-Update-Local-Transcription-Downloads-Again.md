---
title: "An update: local transcription downloads again"
image: "/assets/images/post/onecamp-local-transcription-downloads-again.jpg"
author: "Akash Hadagali"
date: 2026-12-03 16:54:35 +0530
description: "An update for OneCamp, with AI or without: local transcription downloads again. A fresh install with local transcription, or a server turning it on after 30 Nov, couldn't download the speech-to-text image it runs on. The update points at a current image, and nothing else changes."
canonical_url: "https://onemana.dev/blog/an-update-local-transcription-downloads-again"
tags: ["OneCamp", "Release", "Calls", "Self-Hosted", "OpenSource"]
---

If you're new here: [OneCamp](https://onemana.dev) is a self-hosted workspace (chat, tasks, docs, calls, calendar and AI agents) that you install on your own server. It is [open source](https://github.com/OneMana-Soft/OneCamp) and free for up to 25 people.

**If you use local transcription on your own server, or mean to turn it on, take this update, with AI or without.** Since the update in the [last post](https://onemana.dev/blog/your-calendar-in-any-caldav-app-columns-you-can-lock-and-an-update-to-install), two kinds of server couldn't download the speech-to-text image that local transcription runs on: a fresh install with local transcription, and a server that turned local transcription on after 30 Nov. The download stopped with an error, and transcription never started. A server that was already running local transcription kept running, and a server without it was never affected.

**Why it happened.** The maker of the speech-to-text server we bundle withdrew the image that update pointed at. Today's update points at a current one, and that's the only change.

**What we're doing about it.** It's the same trouble the last two updates fixed, and we're sorry it came back. We now check, several times a day, that every image an install downloads is still there, so if one is withdrawn again, we hear about it within hours.

**To update.** There's nothing to migrate, no setting to change and no change to the API. To update a server you run, follow the steps under Updating on the [installation page](https://onemana.dev/docs/installation#updating). Then start local transcription as before with `make stt_up`: now if you use it, or whenever you turn it on. If you don't use local transcription, this update changes nothing on your server. The [changelog](https://onemana.dev/changelog) has the details, and everything else that's new is in the [last post](https://onemana.dev/blog/your-calendar-in-any-caldav-app-columns-you-can-lock-and-an-update-to-install).
