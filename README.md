# DroneShootingGame

A Unity game with Leap Motion interaction. You are a combat drone AI that has begun to develop self-awareness. Trapped inside an unknown facility after an experimental accident, you fly, fight, open portals and collect Memory Diamond Fragments using only hand gestures — and escape toward Oasis.

- **Unity Editor version:** 6000.0.26f1c1
- **Input:** Leap Motion / Ultraleap device (no mouse or keyboard)
- **Course:** CUHK-Shenzhen HCL Human-Computer Interaction, final project (Apr–May 2026)

**Showcase page:** [`index.html`](index.html) — or, once GitHub Pages is enabled from the `main` branch root, <https://prince200506.github.io/DroneShootingGame/>

## Demo

Real gameplay recorded on a laptop with a Leap Motion controller in front of it.

| Gameplay — full-screen view (21 s) | Gameplay — Unity Editor view (42 s) |
| --- | --- |
| ![Gameplay demo](media/demo-gameplay.gif) | ![Editor demo](media/demo-editor.gif) |
| [▶ Watch MP4 (6.0 MB)](media/demo-gameplay.mp4) | [▶ Watch MP4 (12 MB)](media/demo-editor.mp4) |

The GIFs above are 8-second highlights. The full clips are in [`media/`](media/); the videos are compressed web versions (1280×720 H.264) of the original 1080p recordings.

## Gesture controls

Finger-skeleton tracking from the Leap Motion device maps the relative positions of your hand joints to the drone.

| Hand | Gesture | In-game effect |
| --- | --- | --- |
| Left | Move left / right | Drone turns left / right and keeps flying forward, like mouse-look in an FPS |
| Left | Move forward / backward | Drone rises / descends while flying forward |
| Left | Make a fist | Pause flight / hover — stabilise the view and aim |
| Right | Make a fist | Fire weapon |
| Right | Point forward / draw a circle | Open a portal to switch scenes and gain buffs |

## Objectives

- Collect enough **Memory Diamond Fragments** to recover parts of the AI consciousness.
- Defeat a required number of **enemies** in combat scenes to break through the system blockade.
- Use **portals** wisely to switch between rest and combat scenes, gain buffs, recover health, and search for an escape route.
- Enter the **Oasis** scene after meeting the victory conditions. If health reaches zero, the failure screen appears and you can return to the start screen.

## How to run

1. Connect the Leap Motion / Ultraleap device, open the Ultraleap Control Panel and confirm both hands are detected. Play in stable lighting with the tracking area clear.
2. Open the project in Unity Editor **6000.0.26f1c1**, or run the Windows build in this repo: [`Drone Shooting.exe`](Drone%20Shooting.exe).
3. Read the short story on the start screen, press Start, then Continue through the intro to enter the main game.

Full rules: [`Gameplay_Instructions_English.pdf`](Gameplay_Instructions_English.pdf). The complete Unity project is on Google Drive — see [`allAsset.md`](allAsset.md).

## Repo contents

```
.
├── index.html                        # Showcase page (this README's demo, controls, how to run)
├── README.md
├── Drone Shooting.exe                # Windows build
├── Gameplay_Instructions_English.pdf # Full gameplay instructions
├── allAsset.md                        # Link to the full Unity project (Google Drive)
└── media/
    ├── demo-gameplay.mp4 / .gif      # Full-screen gameplay, 21 s
    ├── demo-editor.mp4 / .gif        # Unity Editor gameplay, 42 s
    └── poster-*.jpg                  # Video posters used by index.html
```
