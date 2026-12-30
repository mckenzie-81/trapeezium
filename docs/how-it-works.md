# How it works

Notes on the parts of Trapeezium that took the most thought. [Back to the overview](../README.md)

## Hands that reach real points

Animation clips alone never quite meet the mug. Here a clip handles walking and posture, and a second pass runs after it to place the hands.

Each hand can be given a point in the room, a direction for the fingers and one for the palm. The arm bends to get there. The shoulder adds the last few centimetres, and the back leans only if that is not enough. The fingers close to the thickness of the object, which is then fixed to the hand.

He acts from where he is standing if the thing is within reach. If not, he walks to the nearest clear spot that is.

## Actions as routines

An action such as making tea is written as a routine that reads from top to bottom: go there, reach, grip, lift, pour. Routines can contain others and can run side by side, which is how two people shake hands. Both hands aim at the same moving point between them.

Kay and his visitor share this movement code. The visitor adds his own decisions: knock, wait, come in, sit, leave.

![The handshake](../media/handshake.jpg)

## Clothes

A piece of clothing is in one of three states:

| State | What it is |
|---|---|
| Hanging | On the rail |
| Loose | Simulated cloth: points joined by threads that hardly stretch, held by his hands, pulled by gravity and kept outside his body |
| Worn | Attached to his skeleton, moving with him |

Putting something on moves it from one state to the next. The movements only say where his hands go and what they hold. The fabric does the rest.

## Mattress, beanbag and pillow

The mattress and beanbag keep a grid of heights. Each frame, the parts of a body resting on them press the grid down, and it rises back slowly afterwards. A pillow is a small bag of points joined by springs, so it sags from the hand that carries it and dents under a head.

## Light

Bounced light is too slow to work out live on a fanless laptop, so it was worked out beforehand for eight states of the room (such as morning, afternoon and night with different lamps on). The game mixes them according to the hour, the blinds and the lamps.

![Night](../media/night.jpg)

## The street

The town is built by a script from map data: roads, land and building outlines. The map has no colours, windows or roof shapes for these buildings, so those are estimates. Things the map does not show, such as trees and people, were left out rather than made up.

On the stairs, each foot stays on its own step until the other has passed it. This follows from how far down the flight he is, so it holds whether he goes up, down, slowly or stops.

## A phone as the controller

The game hands a small web page to a phone on the same Wi-Fi. The player scans a QR code, which the game draws itself, and the page opens as a controller. It is served only to a phone that has the code. To the rest of the game it looks like an ordinary gamepad, and the phone also shows what each button would do at that moment.

![The controller page](../media/phone-controller.jpg)

## Saving

The game saves when he finishes doing something, about once a minute, and on closing. It only saves calm moments, never the middle of a movement.

A save is written beside the old one and then swapped in, so a crash partway leaves the last good save intact. The one before that is kept as a backup. In testing, the writer was killed 25 times partway through, and a complete save was left every time.

## Controls

| | Keyboard |
|---|---|
| Do what the prompt says | E |
| Get up, go back | Space |
| Phone | T |
| Use a phone as controller | C |
| First person | V |
| Menu | Esc |

Gamepads work too.
