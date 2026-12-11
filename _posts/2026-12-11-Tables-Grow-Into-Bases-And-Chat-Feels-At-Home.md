---
title: "Tables grow into bases, and chat feels at home"
image: "/assets/images/post/onecamp-tables-bases-cover.jpg"
author: "Akash Hadagali"
date: 2026-12-11 06:41:53 +0530
description: "A new release you can install today, with AI or without. Tables gather into bases with an audience of their own, decide who edits which columns and rows, keep their versions, and mark what changed since you last looked. Chat gains the workspace's own emoji, link previews, sidebar sections you arrange, tabs beside every conversation, Later, and quiet channels that archive themselves. Calendar apps read and write OneCamp's calendar over CalDAV, booking pages share bookings among their hosts, and search saves your searches and finds tables and their rows."
canonical_url: "https://onemana.dev/blog/tables-grow-into-bases-and-chat-feels-at-home"
tags: ["OneCamp", "Tables", "Chat", "Calendar", "Release", "Self-Hosted", "OpenSource"]
---

If you're new here: [OneCamp](https://onemana.dev) is a self-hosted workspace (chat, tasks, docs, calls, calendar and AI agents) that you install on your own server. It is [open source](https://github.com/OneMana-Soft/OneCamp) and free for up to 25 people.

Everything in this post is in a new release you can install today, in both editions: the AI edition and the edition without AI. The [release notes](https://onemana.dev/changelog/2026-12-11-tables-grow-into-bases-and-chat-feels-at-home) list it all, and the [installation guide's Updating section](https://onemana.dev/docs/installation#updating) has the steps. The few things that need AI say so.

Picture a team running a launch from three tables: the budget, the vendors and a content calendar. Until now each table stood on its own and was shared on its own. Now the three sit together in a base the whole launch team can open, with a snapshot taken before the big clean-up, a rule that only the finance lead changes the budget's figures, and a mark on every row that changed while you were away. The talk about it happens in a channel with the team's own emoji, a preview card under every link, and the budget pinned as a tab beside the conversation.

The [last release story](https://onemana.dev/blog/triage-slas-and-a-calendar-for-every-project) brought triage, SLAs and a calendar for every project. Since then, the [post on what reached the demo](https://onemana.dev/blog/your-calendar-in-any-caldav-app-columns-you-can-lock-and-an-update-to-install) showed your calendar in any CalDAV app and columns you can lock, and the [last post](https://onemana.dev/blog/an-update-local-transcription-downloads-again) was a small update for local transcription. All of that demo work is in this release, with a good deal more.

## Tables grow into bases

- **Bases.** Gather tables into a base with an audience of its own, so the people who need them find them together. Take a snapshot of a base and restore it later, or duplicate a base with the tables you can open. A template or an import of several tables makes a base of its own. With AI, describe a base in a sentence and AI builds it, linked tables included.
- **Who edits what.** A table's managers decide who may edit each column and each row, and forms and pastes follow the same rules; with AI, so do AI columns. Managers can also make row templates that editors start new rows from.
- **Versions you can go back to.** A table keeps its versions, a deleted row comes back, and a whole table can be put back to how it stood at a moment. A restore of more than 20,000 changes is refused plainly, rather than left half done.
- **What changed since you looked.** A table marks the changes made since your last look; with AI, edits by AI and agents are marked too. Follow a row, see a mark on every cell that has a comment, and read all of a table's comments in one list.
- **Rules and formulas.** Rules act on a table's rows, on the same engine as project rules, and keep a log of each run. Formulas gain 55 more spreadsheet functions, LOOKUP and whole-column reads among them, and formula columns get totals. With AI, describe a formula in words and AI writes it, or fixes one that doesn't read.
- **Finding text in a big table** goes through an index of its own, so it stays quick.

![The Launch budget table: each item links to rows in the Vendors table, Paid so far adds up what those vendors were paid, and Left is a formula, with totals underneath](/assets/images/post/onecamp-launch-budget-linked-rows.png)

![A table's version history: named moments by Maya Chen, Tom Okafor and Sam Rivera, newest first](/assets/images/post/onecamp-table-versions.png)

## Chat feels at home

- **The workspace's own emoji,** with aliases. Members add them, unless admins keep that to themselves.
- **Link previews.** A link in a message shows a preview card with a picture, and the sender or a channel admin can take a preview off.
- **Your sidebar, your way.** Make sidebar sections of your own, turn on sections that fill themselves, such as Unread and External, and Starred keeps a place of its own.
- **Tabs beside a conversation.** Pin a doc, whiteboard, table, project or link as a tab beside any channel or direct message.
- **Mark unread** from a phone, from a thread reply, or with Alt-click.
- **Later.** Snooze an Inbox notice until a time you choose, from the keyboard too. It comes back unread as its own Later entry, a grouped row snoozes as one, and the badge counts what came back. A notice about your task stays in Priority while it's due or while it holds someone up.
- **Quiet channels archive themselves** after a number of days the workspace chooses. A thread reply keeps a channel active, admins can preview what the next pass would archive, and any channel can be kept out.
- **Slash commands.** `/join`, `/leave`, `/invite`, `/topic`, `/rename`, `/archive` and `/mute` each work as their buttons do.

![The #launch channel: Unread and Launch sections in the sidebar, Launch budget, Run of show and Press page tabs beside the messages, a custom emoji and a link preview](/assets/images/post/onecamp-chat-sections-tabs.jpg)

![The same #launch channel on a phone, in dark mode](/assets/images/post/onecamp-chat-phone-dark.png)

## Your calendar, in the app you already use

- **CalDAV.** Apple Calendar, Thunderbird, DAVx5 and other apps that speak CalDAV read and write your OneCamp calendar with an API token.
- **Your change, kept.** When Google Calendar or Outlook replaces a change you made, the calendar says so in place and lets you put yours back. Admins can check every person's sync link and disconnect one.
- **Booking pages.** Round robin gives each booking to one free host in turn, and never books a host twice for the same time. Owners can write questions for guests, and the page lists the answers. A host's booked events are marked in their own calendar, and moving an event asks its guests again.
- **Time off and away.** Admins can set someone's time off, in that person's own time zone, and a project's lineup and Timeline show who's away. A direct message to someone away gets one away reply per absence, tasks due while their owner is away say so, and pushes and email wait, as they do in focus time.
- **With AI,** the assistant finds a time when a team is free.

![A booking page for a 45-minute test ride with Lena Novak, Tom Okafor and Ravi Menon: Tuesday is picked and its free times show](/assets/images/post/onecamp-booking-page-test-rides.jpg)

## Search you can keep

- **Saved searches.** Save a search and run it again; whoever runs it sees only what they may see.
- **Task filters.** Filter tasks by status, priority, assignee and project, or type `is:open` or `is:done`.
- **Tables in search.** Search finds tables and their rows, and shows what matched.
- **With AI,** Filter with AI turns a sentence into filters.
- The share box finds a member by their whole email address.

## Projects, customers and boards

- **Project roles.** Admins can make project roles of their own, with status rules by role, and a project sets six field rules for who may change what, with a card that says what each allows. Dropping a card in another column asks for its status when it needs one.
- **Views.** A task view can be yours, the project's or the workspace's, and a project names its default view.
- **Customers.** Keep a customers table, quote a request from where it was asked, link it to the tasks that answer it, and see the demand customer by customer. A message can go straight to a project's triage, with its SLA timer running while it waits.
- **Boards.** Invite a guest to a single board, browse a board's version history with previews and copy an old version out, and chat at the cursor. With AI, Ask about this and What's missing? answer from the board's notes and cite each one they used, the board's themes become draft tasks, and a board, a frame or a selection can be written up as a doc.

## Calls

- **Studio sound** gives a fuller voice from Bluetooth headsets, worked out on your device.
- **With AI,** live captions and a recording's transcript come in the language each member picks, by the workspace's own model.
- Someone a call rang who never came hears that they missed it, and a channel huddle rings only the people it names.

## Sent once, even on a shaky connection

A message, reply, doc comment, time entry or mail reply sent again after a lost answer is now made once.

## Fixes

Security fixes. Upgrading is recommended for every install.

- Resetting or changing a password finishes every step it says it has done.
- Two invitations to one address sent at the same moment make one invitation, and two votes at once by one person keep one choice.
- Deactivated members no longer show in lists, search, mentions, `@my_team` or the admins list.
- Deleting a project or a team frees its name, and adding a file to an archived project leaves it archived.
- A task in an archived or deleted project leaves Priority, and a done or cancelled task is never flagged as due while its owner is away.
- "Tomorrow" and other relative due dates fall on your own day, not UTC's, and a day whose midnight a clock change skips keeps its date.
- Find a better time searches the default hours when someone's saved hours can't be used, and says so.
- With AI, the assistant never says an event is scheduled before you confirm it.
- A job title or hobbies emptied in a profile stay empty, and an empty channel topic removes the topic, with the channel's history saying so.
- Reading a thread, or opening a doc or a board, clears what it raised in the Inbox, in every open tab.
- A restricted task shows its lock again in every view.
- A recording the call server lost track of ends with its call, so it plays and can be found.
- An import whose choice couldn't be saved stops and says so, instead of carrying on.
- A report's CSV keeps its Hours column when the hours couldn't be read.
- A typed date its month doesn't have, such as 31 April, is refused instead of rolling on.
- A webhook's delivery log hides anything that looks like a credential, and Send again still works.
- Renaming or recolouring a table's column no longer re-indexes every row.

## Before you update

If OneCamp runs on your own Postgres under a restricted role, have a superuser run `CREATE EXTENSION IF NOT EXISTS pg_trgm;` in its database before you update; a bundled install needs nothing, and the [release notes](https://onemana.dev/changelog/2026-12-11-tables-grow-into-bases-and-chat-feels-at-home) have the rest.

## What's next

The live demo keeps moving, and the next post will say what reached it. If you run OneCamp, the update is ready today; if you don't yet, the [live demo](https://onemana.dev/demo) is the quickest way to try it.
