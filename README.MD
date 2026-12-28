![The Eerie Estate title screen: dripping blood-red letters on a dark grey background](assets/title-screen.png)

```
 _____________________________________________________________
|                                                             |
|                     THE EERIE ESTATE                        |
|                   An Interactive Horror                     |
|                                                             |
|        Copyright (c) 2024 HabadCorp. All rights reserved.   |
|             Release 0 / Serial number 261221                |
|_____________________________________________________________|
```

> **▶ [PLAY NOW at habadolad.com/the-eerie-estate](https://habadolad.com/the-eerie-estate/)**
>
> ⚠️ _This game is under construction. Like the house itself, some doors don't open yet._

---

## A Note Found Nailed to the Door

> _Welcome to the Eerie Estate._
>
> _If you have come this far, you are lost, and the rain will not stop. The door is not locked. It has never needed to be._
>
> _Mind the butler. Do not play the piano. And whatever you do, do not overstay your welcome._
>
> _— The Management_

---

## About the Story

You are lost. It is raining, it is late, and you can't remember the walk here. All you have is a letter in your pocket. You are expected for dinner, it says, and your place is laid.

The house in front of you isn't on any map. It only turns up for people who are lost.

Something behind the door would like to know your name.

The Eerie Estate is a text adventure. There are no pictures to click and no buttons to mash. You read, you think, and you **type what you want to do**. The house answers.

---

## Instructions for Playing

### Talking to the Game

When you see the prompt `>`, the game is waiting for you. Type a short command and press **Enter**. Most commands are a verb, or a verb followed by a thing:

```
>LOOK
>GO NORTH
>TAKE LAMP
>EXAMINE THE PAINTING
```

Capital letters don't matter. `take lamp` works just as well as `TAKE LAMP`.

### Useful Commands

| Command                                        | What it does                                | Short form                   |
| ---------------------------------------------- | ------------------------------------------- | ---------------------------- |
| `LOOK`                                         | Describes where you are                     | `L`                          |
| `NORTH`, `SOUTH`, `EAST`, `WEST`, `UP`, `DOWN` | Moves you in that direction                 | `N`, `S`, `E`, `W`, `U`, `D` |
| `EXAMINE` _thing_                              | Looks closely at something                  | `X`                          |
| `TAKE` _thing_                                 | Picks something up                          |                              |
| `DROP` _thing_                                 | Puts something down                         |                              |
| `INVENTORY`                                    | Lists what you're carrying                  | `I`                          |
| `SCORE`                                        | Shows your score                            |                              |
| `COLOUR`                                       | Switches the screen between grey and purple |                              |
| `HELP`                                         | Reminds you of all this                     |                              |

### The Status Line

The bar at the top of the screen always shows **where you are** on the left, and your **score and number of moves** on the right.

---

## Tips for the Novice Adventurer

1. **EXAMINE everything.** The house hides its secrets in plain sight.
2. **Draw a map.** Real adventurers in the 1980s used pencil and paper. It still works.
3. **Read every description carefully.** If something is mentioned, it's probably there for a reason.
4. **Not every door should be opened.** Some of them are there to test whether you're paying attention.
5. **If you die, don't panic.** You were warned. Try again and choose differently.

---

## Sample Transcript

_This is a preview of how a game might go. What you see in the real game may differ, because the house is still being built._

```
Front Gate
Rain. A battered old door. You don't remember the walk here.
A note is nailed to the wood.

>EXAMINE LETTER
You are expected for dinner. Your place is laid.
The rain has smudged the name of your host.

>OPEN DOOR
The door swings inward with a long, unhappy creak.

>GO IN
Foyer
The air is thick with dust. A broken chandelier hangs above you.
To the north is a dark hallway.

>EXAMINE CHANDELIER
It sways gently, though there is no wind.

>N
The Dark Hallway
Cobwebs brush against your face. An old newspaper lies on a small
table.

>TAKE NEWSPAPER
Taken.

>XYZZY
I don't know the word "xyzzy".
```

---

## Construction Report

The estate is being rebuilt from scratch, by hand, one room at a time. The aim is a playable prototype by **New Year's Eve 2026**.

- [ ] Opening banner and first room
- [ ] Typing commands and seeing them on screen
- [ ] Moving between rooms
- [ ] A status line that updates itself
- [ ] `LOOK`, `EXAMINE`, `TAKE`, `DROP` and `INVENTORY`
- [ ] About 5 rooms
- [ ] One way to win and one way to die
- [ ] Grey and purple colour schemes, switched with `COLOUR`
- [ ] Works on a phone

**Later:** saving and loading, more rooms and puzzles, and ASCII art of the house's residents (the butler is already waiting).

---

## Inspirations

This game wouldn't exist without:

- **Zork and the Infocom games**, for showing that words alone can build a whole world
- **Give Yourself Goosebumps**, for teaching a generation that the wrong choice can be the most fun
- **Encarta MindMaze**, for making a haunted castle out of a CD-ROM encyclopedia

---

## Built With

- HTML, CSS and plain JavaScript (no frameworks)
- The [VT323](https://fonts.google.com/specimen/VT323) font, for that old-monitor feel
- A lot of learning. This game is my way of mastering JavaScript, and every line is written by hand.

---

## We're Never Satisfied

Found a bug? Did the house do something it shouldn't, or a command you expected not work? Please [open an issue](https://github.com/HabadOlad/the-eerie-estate/issues) or [get in touch through my website](https://habadolad.com/contact/), and describe what you typed and what happened. Every report helps make the estate a little more haunted.

---

```
No adventurers were harmed in the making of this game.
Several, however, were never seen again.

HabadCorp - Interactive Fiction Since 2025
```
