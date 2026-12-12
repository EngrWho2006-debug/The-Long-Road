# Description
The Long Road

A small vintage 3D ride through a life.The Long Road is a short, narrative browser game about growing up, told from the saddle of a bicycle. You ride one long road through five chapters of a life. In each place you meet someone who asks you one honest question. Your answer decides the gift they put in your basket, and at the end of the road your choices are woven into a personal letter.
There are no enemies, timers, or scores. The only goal is to keep riding and to listen.

---
## The five chapters

Place	Theme	Person you meet	Possible gifts

1.	The village	Childhood and curiosity:	The postman	A brass key, a pressed marigold

2.	The school town	Learning and friendship:	The teacher	A worn pencil, a folded note

3.	The city	Ambition and belonging:	The street musician	A concert ticket, a tram ticket

4.	The coast	Loss and letting go:	The fisherman	A sea shell, a knotted rope

5.	The hill	Reflection and kindness:	The old gardener	A handful of seeds, a small lantern

---
## Features

Vintage look: sepia color grading, animated film grain, a vignette, flat-shaded low-poly models, and paper-style dialogue cards

A day that becomes a lifetime: the sky moves from morning gold to sunset across the whole ride, and each chapter has its own landscape

Choices that matter: your answers decide the gifts in your basket and the wording of the final letter

Gentle sound: a procedural bicycle bell and a wind that rises as you speed up, made with the Web Audio API (no audio files)

Plays anywhere: keyboard controls on desktop and on-screen buttons on touch devices

One file: a single HTML file with no build step

---
## Controls

| Action | Keyboard | Touch |
|:---|:---:|:---:|
| Pedal | W or ↑ | Pedal button |
| Steer | A / D or ← / → | ‹ and › buttons |
| Ring the bell | Space | Bell button |

---
## Run it

Save the-long-road.html anywhere on your computer.

Open it in a modern browser (Chrome, Edge, Firefox, or Safari).

You need an internet connection the first time, because Three.js and the fonts load from a CDN.
If your browser blocks anything when opening the file directly, serve the folder locally instead:

bash
# Python
python -m http.server 8000

# or Node
npx serve .

Then visit http://localhost:8000/the-long-road.html.

---
## Built with

HTML, CSS, and vanilla JavaScript

Three.js r128 (loaded from cdnjs)

Web Audio API for sound

Google Fonts: IM Fell English and Special Elite
