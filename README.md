# Trapeezium

A third-person game about ordinary life in Accra, made in Unity. You play Kay, a young man just starting out: one studio room, a desk, a kettle, and a friend who turns up at the door.

**Work in progress.** The name is provisional too.

[![Kay at his desk at dusk](media/room-dusk.jpg)](media/trapeezium.mp4)

**[Watch the video](media/trapeezium.mp4)** (53 seconds, with the room's own sound). Everything in it was recorded in the game engine.

## What you can do so far

| | |
|---|---|
| ![Making tea](media/tea.gif) | ![Putting on a hoodie](media/hoodie.gif) |
| **Make tea.** He fills the kettle, waits for it to boil, pours and drinks. | **Change clothes.** Take a piece off the rail and put it on, one arm at a time. |
| ![Opening the door to a friend](media/visit.gif) | ![Lying down on the bed](media/bed.gif) |
| **Have a friend over.** He knocks, you let him in, he sits down and you talk. | **Sleep.** On the bed, at either end of it, or curled up on the beanbag. |

You can also use the PC and phone, pack a laptop into a backpack, work the lamps, blinds and air conditioner, or walk down the stairs and out into the street.

![Walking out of the gate](media/street.gif)

## What makes it interesting

- **Hands touch what they use.** Hands go to real points in the room: the arm bends to reach, the back leans if it has to, and the fingers close to the size of the object.
- **Loose clothes are simulated cloth.** The hoodie in the clip is held by his hands, pulled by gravity and pushed by his body until he is wearing it.
- **Soft things give.** The mattress and beanbag take the shape of whoever is on them and recover slowly.
- **Light follows the clock.** Sun, sky, lamps, blinds and bounced light change through the day.
- **A phone can be the controller.** Scan a code in the game and a controller opens in the phone's browser. There is no app to install.
- **It saves by itself,** in a way that is built to survive a crash halfway through writing.

[How it works](docs/how-it-works.md) goes into each of these.

## More pictures

| | |
|---|---|
| ![Afternoon light in the room](media/room-afternoon.jpg) | ![At the desk](media/desk-afternoon.jpg) |
| ![On the street](media/street.jpg) | ![Night](media/night.jpg) |
| ![Choosing what to say](media/conversation.jpg) | ![Pause menu](media/pause-menu.jpg) |

![The controller page on a phone](media/phone-controller.jpg)

## Where it stands

- The room, the stairs and the walk outside are playable.
- The visiting friend is a plain grey stand-in. His real look and his lines are still to come, and the current dialogue is marked as placeholder in the game.
- Outside, the roads and building outlines come from map data. Wall colours, windows, roofs and heights are estimates, and Kay's own building is invented.
- Next: the friend's real character, the first story event, and a car.

## Built with

Unity 6 (URP), C#, Burst, and the Unity Input System. The controller page is plain HTML and JavaScript.

This repository holds pictures, video and documentation. The project and its source are not included.

## Credits

- Character and animations: [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) (MIT), with changes
- Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL)
- Building outlines: [Google Open Buildings](https://sites.research.google/gr/open-buildings/) (CC BY 4.0)
- Ground heights: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/) (SRTM and other sources)
- Ground, wall and roof textures outdoors: [Poly Haven](https://polyhaven.com) (CC0)

The game, pictures and video are © the author. All rights reserved, apart from the third-party work above.
