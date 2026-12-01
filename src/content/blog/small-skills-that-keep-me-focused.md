---
title: 'Small skills that keep me focused'
description: "A handful of very small Claude Code skills I use every day. Not groundbreaking, but they take a task off my plate, so I stay with what I'm doing."
pubDate: 2026-12-01
writtenBy: assisted
---

Just a small tips-and-tricks post this time: a handful of very small utility skills I use every day. What they have in common is that they take a task off my plate, so I can stay with what I'm doing instead of drifting off to something else. 

They're not groundbreaking by any means. 
But they make repetitive, slightly annoying things just that little bit easier, just enough for me to be able to use them as a habit. 

## /add-todo
I'm a long-time [Things3](https://culturedcode.com/things/) user. I love the slick looks of their app, the one-time payments and their never-failing and immediate sync between my devices.  

So say I'm in the middle of explaining to Claude what I want, and a thought pops up, something I need to do later. Related or unrelated, doesn't matter. 

Now I just say it (when I'm alone at the office, quite literally: out loud even). 
> todo: check why that test is flaky

And I keep talking without losing my train of thought. [add-todo](https://github.com/bverbeken/skills/tree/main/add-todo) picks it up and adds it to Things3. It finds the right project in Things3, skips it if the todo is already there, and if I say "todo today: …", it sets the day too.

## /copy-formatted

I often ask Claude to write something that goes to a person: an email, a PR comment, a customer support reply. But when I paste it, the links, code, formatting get lost. 

[copy-formatted](https://github.com/bverbeken/skills/tree/main/copy-formatted) puts the text on the clipboard as both rich text and Markdown. Wherever I paste it, links stay links and code stays code. I use it for pretty much anything I send to a human.

## /copy-next-prompt

I introduced this one in a previous post ([My agents gave me range anxiety](/blog/my-agents-gave-me-range-anxiety/)): clearing the context often keeps my sessions cheap and focused, but `/clear` also wipes everything Claude and I just agreed on.

[copy-next-prompt](https://github.com/bverbeken/skills/tree/main/copy-next-prompt) writes a prompt for the next step, 15 lines at most, and puts it on the clipboard. I `/clear`, paste, and carry on. I've only been using it for a few weeks, but I already clear the context a lot more often than before.

## /remind-me

On a normal day, I have 6 to 8 terminal tabs open. I give each one its own color, and a home-built sticky notes app tells me what each one is about (more or less). What neither of them tells me is whether I can close the tab.

That's what [remind-me](https://github.com/bverbeken/skills/tree/main/remind-me) is for. It gives me three lines: what the session was about, whether its memory is saved (it saves anything worth keeping first), and whether I can close it. For that last one, it checks for uncommitted changes, running tasks and open questions.

## Keep my Mac awake

The last one isn't a skill at all. When an agent is in for a long run, or when I walk away from my desk, I ask Claude, in plain words, to keep my Mac from going to sleep. It simply runs `caffeinate`.  

But the cool thing is: I can simply tell it to still go to sleep after the work is done. `caffeinate -w <pid>` does exactly that, but I'd first have to go and find the right process. Again, it's just that little bit easier, just enough for me to actually use it instead of deciding 'not right now'.
