<p align="center">
  <img src="clips/hero.gif" width="720" alt="Litre is flicked across the desktop, sticks to the edge of the screen and changes shape to fit">
</p>

<h1 align="center">Litre</h1>

<p align="center">
  A small hardware monitor for small PCs.<br>
  Temperatures, fans and FPS in one little widget that's nice to look at.
</p>

<p align="center">
  <a href="https://github.com/litre-app/litre/releases/latest"><b>Download the latest version</b></a><br>
  For 64-bit Windows.
</p>

> **Litre is an early beta.** So far it has been tested on three PCs, so expect a few rough edges. If you find one, please [tell us](#found-a-problem).

## Flick it, and it sticks

<img src="clips/throw.gif" width="480" alt="Litre is thrown to the top of the screen, turns horizontal, and turns back when it is thrown off again">

Drag Litre anywhere, or flick it at an edge. It lands, sticks and changes shape to fit: vertical at the sides, horizontal at the top and bottom.

## Pick a look

<img src="clips/styles.gif" width="480" alt="Litre changing from Duo to Vessel, Card and T1 in Settings">

- **Duo:** two glowing squares for your CPU and GPU, and everything else in neat lines
- **Vessel:** boxes that fill up as things get warmer
- **Card:** clear numbers with small graphs
- **T1:** a drawing of a small PC, with fans that turn
- **Tile:** one reading at a time

## Make it yours

<img src="clips/themes.gif" width="480" alt="Litre changes colour as different themes are picked in Settings">

Eight themes are ready to go, and you can make your own. Pick colours from a grid, a spectrum or sliders, or use the eyedropper to match something on your screen. Give it a name and it's yours to keep.

## It moves when you do

<img src="clips/vessel.gif" width="480" alt="The liquid in Vessel sloshes as Litre is moved">

The liquid in Vessel rises with your readings, and sloshes when you move it.

## It knows when to nap

<img src="clips/sleep.gif" width="480" alt="Litre shrinks into a small black blob at the edge of the screen, breathes, and lets out a few z's">

Switch on Do not disturb and Litre curls up into a little blob. It breathes, and now and then a few z's drift up. It naps by itself when you leave your PC too, and wakes up when you're back.

<img src="clips/blob.gif" width="480" alt="The blob is flicked around the screen, stretches and sticks to the edges">

You can flick the blob around as well. It stretches, splats and sticks.

## Small when you want it

<img src="clips/mini.gif" width="480" alt="Litre shrinks to a tiny tab at the edge of the screen and opens again when the pointer reaches it">

Leave Litre at an edge and it can shrink to **Mini**, a tiny tab with your temperatures. Point at it and it opens again.

When a game starts, Litre slims down and shows your FPS. Choose a slim strip, or Mini. When you finish, you get a short summary of how it went.

## The details are there when you want them

<img src="clips/details.gif" width="480" alt="The pointer rests on the CPU temperature and a card with a graph opens">

Rest the pointer on a reading, or click it, to see its graph and more. Pin the ones you want to keep an eye on.

## Getting started

1. [Download the latest version](https://github.com/litre-app/litre/releases/latest) and pick the file ending in `.zip`.
2. Right-click it, choose **Extract All**, and keep the whole folder together.
3. Open **Litre.exe**. Windows asks for administrator rights, because the temperature and fan sensors can't be read without them.
4. If your CPU temperature is missing, Litre offers to open the page for [PawnIO](https://github.com/namazso/PawnIO.Setup/releases). It's a free sensor driver that other monitoring apps use too. Install it, then open Litre again.

That's it. After this, Litre can update itself, and it always asks first.

<details>
<summary><b>Windows is warning me. Why?</b></summary>

Litre isn't signed with a paid certificate yet, so Windows doesn't recognise it and may say "Windows protected your PC". If you downloaded it from this page and you're happy to go on, choose **More info**, then **Run anyway**. If you got it from anywhere else, don't open it.

On some PCs, a Windows feature called Smart App Control blocks unsigned apps completely. If that happens, please leave it switched on. Litre can't run on your PC for now.

</details>

<details>
<summary><b>Does it work with online games?</b></summary>

Litre stays out of your games. It runs in its own window, doesn't change games or load anything into them, and its FPS counter only listens to what Windows reports.

It does use a sensor driver, PawnIO, and anti-cheats make their own rules, which can change at any time. We can't promise that Litre is safe with every game. **If you're unsure about a game, quit Litre first.**

| Game | What we've seen so far |
|---|---|
| Forza Horizon 6 | Played with Litre open, no problems (December 2026) |
| Roblox | Played with Litre open, no problems (December 2026) |
| Arc Raiders | Litre not tried yet. FanControl, which uses the same driver, was open, no problems (October 2026) |
| FACEIT | Asks for the latest version of PawnIO. Litre not tried yet |
| Overwatch, Call of Duty, Fortnite | Not tried yet |

Each of these is one person's PC, so please don't take it as a guarantee.

</details>

<details>
<summary><b>Litre disappears in my game</b></summary>

Some games take over the whole screen, and nothing can show on top of them. In the game's display settings, choose borderless or windowed full screen instead.

</details>

<details>
<summary><b>How do I remove it?</b></summary>

1. In Settings, General, switch off **Start with Windows** if you turned it on.
2. Right-click Litre and choose **Quit**.
3. Delete the Litre folder, and `%AppData%\Litre` for its settings.
4. PawnIO has its own entry in Windows' list of installed apps. Leave it if another app uses it, such as FanControl.

</details>

## Your PC stays your business

- Settings and records stay on your PC.
- Litre doesn't look at your screen. The one exception is the eyedropper, which only reads the small spot under your mouse while you're picking a colour.
- Litre never sends anything about you or your PC by itself.
- A problem report only goes when you press **Send**, and you can read every word first.
- Once a day, Litre looks on this page for a newer version. You can switch that off in Settings.

The README in the download explains this in full.

## Found a problem?

Right-click Litre, choose **Tools**, then **Report a problem**. You don't need an account, and you choose what goes with it.

What helps us most is hearing about PCs we haven't tried. Do the temperatures and fans match another app? Is anything missing, or showing a dash?

## Thank you

Litre reads sensors with [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) and other free libraries. They're all listed in `THIRD-PARTY.txt` in the download.
