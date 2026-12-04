# Flappy Bird — Java 2D Arcade Game

[https://img.shields.io/badge/Java-JDK%208%2B-ED8B00?style=flat&logo=openjdk&logoColor=white]
[https://img.shields.io/badge/GUI-Swing%20%26%20AWT-007396?style=flat]
[https://img.shields.io/badge/Audio-Java%20Sound%20API-4CAF50?style=flat]

A classic 2D **Flappy Bird** desktop arcade game built entirely with **Core Java**, **Java Swing**, **AWT**, and the **Java Sound API**—requiring zero external dependencies. The game includes a pre-game login interface with a password visibility toggle, smooth 60 FPS physics, procedurally positioned pipes, real-time scoring, collision detection, and looping background music.

---

## Features

- **User Login Screen:** Dedicated authentication window (`360x450`) before launching gameplay, complete with a show/hide password toggle.
- **Smooth 60 FPS Game Loop:** Powered by `javax.swing.Timer` for responsive gravity (`velocityY`), jump mechanics, and steady horizontal pipe movement (`velocityX = -4`).
- **Dynamic Pipe Generation:** Automatically spawns upper and lower pipes every `1500ms` at randomized vertical offsets.
- **Collision Detection & Restart Flow:** Detects collisions with pipes or falling below the viewport, stops background audio cleanly, and prompts a restart dialog.
- **Live Score Tracking:** Awards `1` point for each pair of pipes cleared (`0.5` per pipe) and displays the live integer score on-screen.
- **Looping Background Audio:** Plays `Flappy Bird Theme Song.wav` continuously during gameplay using `javax.sound.sampled.Clip`.

## Tech Stack

- **Language:** Java (JDK 8 or higher)
- **GUI & Rendering:** Java Swing (`javax.swing.*`), Java AWT (`java.awt.*`, `java.awt.event.*`)
- **Audio Engine:** Java Sound API (`javax.sound.sampled.*`)
- **External Dependencies:** None (Pure Standard Library)

## Architecture & Core Classes

| File | Class | Responsibility |
| :--- | :--- | :--- |
| `StartGame.java` | `StartGame` | Application entry point (`main`). Launches `LoginScreen` and initializes the `360x640` `JFrame` hosting the `FlappyBird` panel. |
| `LoginScreen.java` | `LoginScreen` | Renders the `360x450` login UI, handles credential validation, password visibility toggling, and transitions into the game window. |
| `FlappyBird.java` | `FlappyBird` (`Bird`, `pipe`) | Core `JPanel` implementing `ActionListener` and `KeyListener`. Manages the 60 FPS render/update loop, pipe spawning timer, gravity, collision detection, and scoring. |
| `SoundManager.java` | `SoundManager` | Loads and loops `Flappy Bird Theme Song.wav` via `Clip.LOOP_CONTINUOUSLY` and releases audio resources on game over. |

## Repository Layout

```text
Java_Project_Game/
└── FluppyBird/
    ├── .vscode/
    │   └── settings.json
    ├── bin/                         # Compiled class files and bundled assets
    ├── src/
    │   ├── StartGame.java           # Entry point & game window
    │   ├── LoginScreen.java         # Login GUI & authentication
    │   ├── FlappyBird.java          # Core game engine & rendering
    │   ├── SoundManager.java        # Background music controller
    │   ├── Flappy Bird Theme Song.wav
    │   ├── flappybirdbg.png
    │   ├── flappybird.png
    │   ├── toppipe.png
    │   ├── bottompipe.png
    │   ├── eye_open.png
    │   └── eye_close.png
    └── README.md
