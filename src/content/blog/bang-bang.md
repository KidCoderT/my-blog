---
title: Bang Bang
description: I made a game where a guy in a wheelchair moves ONLY with shotgun recoil. In three days. For a game jam.
date: 14-12-2026
tags:
  - tech
  - project
  - game
---

![[bang-bang-cover.png|Carton de Rect on his comic burst, next to a trick shot from the game]]

Winter Break! After 4 months in Singapore, I'm back home. And what better way to kill time than to make a game! And just my luck, [NUS Game Dev Group](https://nusgdg.itch.io/) hosted a hackathon! The annual [GameCraft](https://itch.io/jam/nusgdg-gamecraft-2026). It ran from 5th to 12th December... and I only started on the 10th.

The theme was **Bang**. I wanted slow-mo (Superhot vibes) and I wanted trick shots like the ones in Devil May Cry.

Idea 1: a puzzle game where you shoot, rebound, and try to get a bullet to kill something with cool tricks. But it was buggy and not really fun. So I scrapped it.

Idea 2: a movement game. A platformer where the player moves AND can trick shot. I call it *veteran sense*: he's so good that if he focuses, he can shoot a bullet and rebound it in any direction he wants!

The final game I made: you play a square war veteran in a wheelchair, and the only way he can move is by firing his shotgun. No motor. No legs. Just recoil and tricks!

It's called **Bang Bang**, and I'm honestly SO proud of this one.

Here's the trailer (turn the sound on!):

<video controls playsinline preload="none" width="1280" height="720" poster="/my-blog/bang-bang-poster.jpg" src="/my-blog/bang-bang.mp4" aria-label="Bang Bang trailer: Carton rolls, flies and trick-shots his way around with shotgun recoil"></video>

![[bang-bang-trickshot.gif|Catching a sniper's bullet in slow motion and sending it straight back at him]]

That's the trick shot. Hold slow-mo, catch the sniper's bullet in mid-air, and post it right back to him. When this worked for the first time I literally shouted in my room HAHA.

## The story (yes there's a story)

![[bang-bang-icon.png|The game's icon: Carton de Rect in his wheelchair, shotgun out, on a comic-book explosion]]

The hero is **Carton de Rect** (named after Carton de Wiart. Look him up, the man was unkillable). He's a square. He lost both legs at the front, and the nurse tells him his war is over.

He sees a wheelchair. He sees a shotgun. He has an idea.

![[bang-bang-comic.png|The opening comic: the nurse, the wheelchair, the shotgun, and the idea]]

The war is the Edged (squares) against the Curved (circles). Yeah, it's a shapes war. I think it's funny and I'm keeping it. (I drew a comic panel of a square vs a circle in class, so that was my inspiration.)

![[square-vs-circle-comic-panel.png|My in-class doodle: a square vs a circle]]

## How it plays

You aim with the mouse and left click to fire. The gun kicks you the **opposite** way. So:

- **Fire behind you** to roll forward.
- **Fire at the floor** to fly.
- **Land somewhere** you can shoot back from.

You only have two shells, and they reload when your wheels touch the ground. So every jump is a little gamble.

![[bang-bang-recoil-hop.png|One blast at the ground and Carton flies out over the river]]

Then the cool part: **hold right click (or Space) and time slows to a crawl.** Every bullet in the air, yours and theirs, you can catch and send wherever you're aiming. The aim line turns gold when it's going to hit. Cannonballs too!

![[bang-bang-catch.png|A cannonball caught in slow time, with the gold line pointing back at the cannon]]

There are 10 levels across 3 acts, and each act changes how bullets work:

- **The Plains:** slugs bury themselves in the dirt.
- **The Timber Fort:** wood stops them, steel plates bounce them.
- **The Hideout:** everything is steel. Every. Shot. Ricochets.

And there's **Normal** and **Hard**. On Normal your own ricochets can't hurt you. On Hard every bullet hurts, even yours. Just like real life. Play Hard. Hard is the real game.

![[bang-bang-finale.png|The last level's second wave: two sniper lasers and a grunt on him mid-hop]]

## How I built it

It's written in **Go**, with [Ebitengine](https://ebitengine.org) for the game and [Chipmunk2D](https://github.com/jakecoffman/cp) for the physics. It runs in the browser (WebAssembly) and as a Windows exe.

Real talk: I built this **with AI**. Claude Code wrote most of the code. I did the design, the playtesting, and a LOT of "no that feels wrong, change it". And that second part IS the game dev. The AI can write a physics loop. It can't tell you the jump feels floaty, or a level is boring, or a tutorial message is confusing. You only find that by playing it. Again. And again. And again.

All of it happened in about **3 days** (10 to 12 Dec), and it came out to 80+ commits. The first commit is literally called "Restart Bang as a wheelchair shotgun side-scroller", because remember idea 1? Yeah. Restart.

A few rules I set for myself:

- **One art pack only.** Everything is from [Kenney's](https://kenney.nl) free Scribble Platformer pack (white line art, tinted in code), plus shapes drawn in code. One pack = it actually looks like one game.
- **No audio files.** Every sound effect and all the music is synthesized in code. There's a fife-and-drum march that gets more intense act by act, a funk groove for the menus, and a chiptune when you win.
- **Small changes.** Once the feel was right, I stopped letting anything big change it.

### Stuff that broke along the way

Every one of these came from actually playing the thing:

- **It ran at 20 fps in the browser.** It was perfect on desktop, and a slideshow on itch. The problem was drawing every shape smooth (anti-aliased) every single frame. I had Claude switch to stamping pre-drawn shapes and batching them together, and it went from **~20 fps to ~95**. Lesson: test on the platform people will actually play on.
- **A sniper bullet went straight through my head.** I was in slow-mo, I SAW the bullet hit me, and nothing happened. Turns out the hitbox covered the wheel and the body, but not the helmet on top. Lesson: if the player can see it, it should be able to get hit.
- **Getting shot didn't break slow-mo.** You could take a hit and just keep calmly aiming like nothing happened. Now getting hit kicks you out of slow-mo, and you have to let go and press again. Way more tense.
- **The level select jittered.** Moving your mouse between levels made the little character jump back and forth. Now he waits 0.2 seconds and hops over in a smooth curve, in case you're changing your mind. Tiny thing, but it makes the menu feel SO much better.
- **One chance to learn the main mechanic.** The first level had one cannon to teach you the slow-mo catch, and if you fumbled it, that was it. Now it has two: miss the first one, and the second gives you another go (and if you nail it first try, it doesn't nag you again).

## Results

Sadly.... I couldn't make it. To get the game judged you needed at least one teammate to be in SG... and I went solo.... sooooooooo yeah. No win. But I learnt some valuable lessons.

1. Read the fine print.... (I was really hoping to win)
2. Hot take: Godot vs Unity..... I think for game development, especially 2D, game engines might be overrated. No Godot, no Unity. Just Go + Ebitengine, ~95 fps in the browser, and a full game with 10 levels in 3 days.

## Try it!

You can play it in your browser here: **[Bang Bang on itch.io](https://kidcodert.itch.io/bang-bang)**. It plays best with a mouse, but if ur some crazy touchpad warrior (🫡) hold Space/Shift for slow-mo instead of right click.

If you play it, tell me your fastest **Hard** run, and your best trick shot. I wanna see them!!!
