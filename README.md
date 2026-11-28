# Picture Match Game

A simple Unity game made to help **elderly people** keep their memory and recognition skills
active. Each level shows a word and a few pictures, and the player taps the picture that matches
the word. It uses big buttons and large pictures, so it's easy to play on a touch screen.

## How it plays

1. **Menu**: a caregiver picks the player's name from a list, enters the date (`dd.mm.yyyy`)
   and presses **START**.
2. **Level 1**: the word **OLD** with several pictures. Tap the one that matches.
3. **Level 2**: the word **FLOWER** with pictures of flowers and cars. Tap the flower.
4. **Finish** screen. **QUIT** is available on every screen.

## Tech stack

- [Unity](https://unity.com/) **2017.1.1f1**
- C# scripts with Unity UI (buttons, dropdown, input field) and `SceneManager` for the levels

## Running the project

1. Install **Unity Hub** and, from the [Unity download archive](https://unity.com/releases/editor/archive),
   Unity **2017.1.1f1** (or another 2017.x version).
2. Clone the repository:

   ```bash
   git clone https://github.com/mhkbgd/Picture-Match-Game.git
   ```

3. In Unity Hub choose **Add** (or **Open**) and select the `Picture-Match-Game` folder. The
   first time, Unity rebuilds its `Library` cache, which takes a minute.
4. Open `Assets/Scene/Menu.unity` and press **Play**.

Newer Unity versions (for example 2019.4 or 2020.3 LTS) can also open the project. Unity
asks to upgrade it first. Make a copy before you do, because an upgraded project can't be
opened in 2017.x again.

### Building

**File → Build Settings** lists the scenes in order (`Menu`, `level1`, `level2`, `level3`).
Pick a platform (PC, Mac & Linux Standalone, or Android for tablets) and press **Build**.

## Project structure

```
Assets/
├── Art/                 Pictures used in the levels and the background
├── Scene/
│   ├── Menu.unity       Player selection, date, START / QUIT
│   ├── level1.unity     "OLD"
│   ├── level2.unity     "FLOWER"
│   ├── level3.unity     Finish screen
│   └── mahmud.unity     Test scene
└── Scripts/
    ├── MenuBehavior.cs  Menu buttons, player selection, CSV log file
    └── level.cs         Moves from one level to the next
ProjectSettings/         Unity project settings
```

## Status and ideas

This is an early prototype. Right now both right and wrong answers move on to the next level,
and the CSV log written from the menu holds sample rows. Good next steps would be:

- Count right and wrong answers and save them per player and date, so caregivers can follow
  progress over time
- Write the log to `Application.persistentDataPath` (it currently writes to the root of the
  drive, which usually isn't allowed)
- Load players and levels from a file instead of hard-coding them
