---
title: "Your calendar in any CalDAV app, columns you can lock, and an update to install"
image: "/assets/images/post/onecamp-caldav-locked-columns-update.jpg"
author: "Akash Hadagali"
date: 2026-11-30 22:27:22 +0530
description: "On the demo now: Apple Calendar, Thunderbird and DAVx5 keep your OneCamp calendar in step both ways, booking pages can have a team, and time off holds your notifications. Table owners can lock columns to chosen people, project admins can let mail into Triage, and with AI a board answers questions about what's on it. There's also an update for every install, with AI or without: local transcription starts again, and sensitivity labels now hold wherever content leaves the workspace."
canonical_url: "https://onemana.dev/blog/your-calendar-in-any-caldav-app-columns-you-can-lock-and-an-update-to-install"
tags: ["OneCamp", "Calendar", "Tables", "Security", "AI", "Release", "Self-Hosted", "OpenSource"]
---

If you're new here: [OneCamp](https://onemana.dev) is a self-hosted workspace (chat, tasks, docs, calls, calendar and AI agents) that you install on your own server. It is [open source](https://github.com/OneMana-Soft/OneCamp) and free for up to 25 people.

Since the [last post](https://onemana.dev/blog/an-update-local-transcription-starts-again), the [live demo](https://onemana.dev/demo) has picked up a good deal you can try today: your calendar in the calendar app you already use, booking pages run by a team, time off that holds your notifications, columns and rows you can lock, and mail that lands in a project's Triage. None of that is in a release you can install yet; it arrives in the next one.

What you can install today is a small update, with AI or without, and we recommend that every install takes it: local transcription starts again, and sensitivity labels now hold wherever content leaves the workspace. It's described at the end of this post.

## Your calendar, in the app you already use

Apple Calendar, Thunderbird, DAVx5 and other CalDAV apps can now show your OneCamp calendar and stay in step with it. Add a CalDAV account in the app with your OneCamp API address and an API token. With a token that may read your calendar, new, changed and deleted OneCamp events reach the app on its next sync. With a token that may also write it, the app can add, change and delete your OneCamp events too: guests answer invitations from their own app, and organisers add and remove guests.

When Google Calendar or Outlook replaces a change you made in OneCamp, your version is kept, and you can put it back.

When an event moves, guests' answers to the old time no longer count. They're asked again, and the guest list shows who declined the old time, and when. Whoever moves the event, from OneCamp or from their calendar app, keeps their own answer.

With AI, you can ask the assistant when your team is free, and it suggests times that fit everyone's working hours. And switching between calendar views now draws once, so it's quicker.

## Booking pages with a team

A booking page can now have a team. Ask its members to host together, and guests are offered only the times when everyone is free. Or have them take turns: each booking goes to the next free host, and only that host is told and hosts the meeting. Every host accepts before the page books them, and the public page names who the guest will meet.

## Time off that holds your notifications

Time off now works like focus time. Your notifications wait until you're back, while urgent ones and your VIPs still get through, and teammates see "away until" and the day you're back on your profile and in a direct message.

Send a direct message to someone who's on time off, and OneCamp tells you once, in that conversation, when they'll be back. Tasks that fall due while their owner is away are marked on lists, boards and the Timeline.

## Columns and rows you can lock

A table's owner can now decide who edits what, from Share, under Rows and columns. Lock a column so only the people you name edit it. Or leave each row to its own people: the person who added it and the people in its People column edit it, and the owner and admins edit every row.

Someone who can't edit a cell sees that it's locked, and why, in the grid and on the row's page. The rules hold for every change, whether it comes from the grid, the API, an AI tool or a form.

## With AI, boards that answer back

Select some notes or a frame on a board and choose Ask about this. The assistant answers from what you selected and points to the items it used, and anything it drafts sits on the board for you to keep or drop. On a flow, What's missing? suggests the steps it lacks.

After Cluster has sorted a board into themes, Draft tasks proposes a task for each person from them, with an owner and a date. Approve them in one list, and they become tasks in a project.

Only people who can edit the board can use these, and only the items you selected go to the AI.

## Projects, chat and the Inbox

- **Mail into Triage.** A project's admins can connect a mailbox to the project, and mail sent to it waits in Triage with the rest of the new work, marked Mail. They can test the mailbox, pause it, change it or disconnect it, and see when it was last checked. On the demo, it's connected to a practice mailbox.
- **Your own tasks, even as a commenter.** Someone who can only comment on a project can still work on a task assigned to them, changing its status, dates and fields, wherever the project lets its members work.
- **New task lists every project you can add to,** not only the ones you run, with you first among the people as Me. A doc's Make a task in… does the same.
- **The Inbox says who set Urgent** on a task of yours, and a push about several tasks opens the Inbox.
- **Ring the people you choose.** In a channel call, Ring calls up to seven of the channel's members, and a huddle rings only the people you invite.
- **Missed calls, told to the right people.** Someone a call rang who never came hears that they missed it. Someone who declined it never does.
- **Reading clears the Inbox.** Reading a thread, or opening a doc or board, clears what it raised in your Inbox, and the badge drops on your other tabs and devices as well.

## Smaller things

- Share boxes find a teammate by their email address, and share dialogs take a name or an email address in one box.
- People pickers no longer offer someone who has been deactivated.
- A deleted or archived project or team frees its name for a new one.
- An archived project takes no new files, updates or logged time until it's restored.
- An import keeps every choice you make in its wizard (options, statuses and priorities), or tells you which one it couldn't keep.
- In a table, Tab to a select, multi-select or date cell and press Enter to open its picker.
- Opening a task beside the page no longer makes the page jump.
- With AI, a due date the assistant keeps track of stays on its day in digests, nudges and team reports, and counts as overdue in its owner's time zone.

## An update for every install

**If you run OneCamp, update today, with AI or without.** Today's update does two things.

**Local transcription starts again.** Local transcription couldn't start on a server that didn't already hold a copy of the speech-to-text server it runs: the maker of that server withdrew the image the last update pointed at, so the download failed. The update points at a current image. If you use local transcription, start it again after you update with `make stt_up`, so it picks up the new image.

**Sensitivity labels hold wherever content leaves the workspace.** [Labels](https://onemana.dev/blog/labels-for-sensitive-work-private-mode-on-boards-and-dashboards) keep sensitive work where it belongs. Now exports, search, sharing and publishing all ask the same check before labelled content goes anywhere.

Before you update:

- One database migration adds two columns to item labels. The update applies it after taking a backup, and it doesn't rewrite the table.
- There are no settings to change.
- One API change: reading a doc through the API now answers `403` with the code `label_forbids` when the doc's sensitivity label keeps it in the workspace, just as exporting it from the app does.

To update a server you run, follow the steps under Updating on the [installation page](https://onemana.dev/docs/installation#updating), and the [changelog](https://onemana.dev/changelog) has the details. Everything else in the release you can install is in its [release story](https://onemana.dev/blog/triage-slas-and-a-calendar-for-every-project).
