<div align="center">

# 🚀 Project HAIL MARY

### A narrative-driven sci-fi space combat game about Memory

> *"You were sent alone. You were humanity's last hope. You just don't remember it yet."*

![Unity](https://img.shields.io/badge/Engine-Unity-black?logo=unity)
![C#](https://img.shields.io/badge/Language-C%23-purple)
![UI](https://img.shields.io/badge/UI-UI%20Toolkit-informational)
![Genre](https://img.shields.io/badge/Genre-Sci--Fi%20%7C%20Action-blue)

<img src="docs/screenshots/main-menu.jpg" alt="Project Hail Mary main menu" width="100%">

</div>

---

## 📖 Overview

**Project HAIL MARY** is a narrative-driven sci-fi space combat game built in Unity around the theme of **Memory**.

You play as **Ryland Grace**, a scientist who wakes up alone aboard an abandoned spacecraft with no memory of who he is, what his mission is, or how he got there. Through environmental interaction and cinematic flashbacks, he pieces together the truth: Earth's sun is dying, and he was sent alone on a one-way mission as humanity's last hope.

Once the memories return, the game shifts from quiet, atmospheric exploration to fast-paced combat, where you pilot a fighter through an asteroid field against hostile ships.

> *This project was developed as a Computer Animation course project. It is an unofficial, non-commercial work inspired by science-fiction stories of isolation, sacrifice, and survival in deep space.*

---

## 🎮 Gameplay

The game consists of three scenes:

| Scene | Description |
|-------|-------------|
| **Main Menu** | Animated background camera, UI Toolkit interface, and scene navigation. |
| **Intro** | A cinematic sequence in a dimly lit spacecraft medical bay. Move through the environment, interact with objects, look out of the space window, and trigger flashbacks with Commander Eva that reveal the mission. |
| **Space Combat** | Pilot a fighter spacecraft through an asteroid field, destroy all enemy ships, and survive long enough to complete the mission. |

---

## 🕹️ Controls

### Intro Scene

| Input | Action |
|-------|--------|
| `W` `A` `S` `D` | Character movement |
| Mouse | Camera look |

### Space Combat

| Input | Action |
|-------|--------|
| `W` / `S` | Pitch up / down |
| `A` / `D` | Roll left / right |
| `Q` / `E` | Yaw left / right |
| `Shift` | Boost / accelerate |
| Mouse movement | Aim / steer |
| Left Mouse Button | Fire weapons |

---

## ✨ Features

- 🛸 **Six-direction space flight**: thrust, pitch, roll, and yaw with responsive mouse aiming
- 🤖 **PID-controlled enemy AI**: enemy ships track the player, launch missiles, and manage shields dynamically instead of following scripted paths
- 💥 **Combat systems**: emissive lasers, missiles, shields, and explosion effects
- ☄️ **Asteroid field**: environmental hazards with collision detection between ships, asteroids, projectiles, shields, and movement boundaries
- 🎯 **Tactical HUD**: radar tracking, enemy reticles, tracking indicators, and targeting assistance
- 🎬 **Cinematic intro**: character animation, flashbacks, camera wobble, flashing emergency lighting, and scene transitions
- 🎨 **Modern UI**: menus built with Unity UI Toolkit (UI Document, UXML, and USS)
- 💡 **Mood-driven lighting**: low-light, high-contrast interiors against the glow of open-space combat

---

## 🧠 How Memory Shapes the Game

Memory is both the story and the structure of the game. The player starts with nothing and reconstructs the mission through environmental storytelling, flashbacks, lighting, and animation. The contrast between the quiet intro and the intense combat reflects the protagonist remembering both his mission and the responsibility placed upon him.

---

## 📸 Screenshots

### Main Menu
<p align="center">
  <img src="docs/screenshots/main-menu.jpg" alt="Main menu with UI Toolkit interface and animated background" width="90%">
</p>

### Intro: Waking Up in the Medical Bay
<p align="center">
  <img src="docs/screenshots/intro.png" alt="Ryland Grace wakes up, stumbles through the spacecraft, and looks out of the window" width="90%">
</p>

### Flashback: Commander Eva
<p align="center">
  <img src="docs/screenshots/flashback.png" alt="Flashback sequence with Commander Eva explaining the mission" width="90%">
</p>

### Space Combat
<p align="center">
  <img src="docs/screenshots/gameplay.png" alt="Cockpit view of the fighter in the asteroid field with radar tracking" width="90%">
</p>

### Enemy AI and Shields
<p align="center">
  <img src="docs/screenshots/enemy-ai.png" alt="Enemy fighters tracking the player and an enemy ship protected by an energy shield" width="90%">
</p>

---

## 🛠️ Tech Stack

| Area | Details |
|------|---------|
| Engine | Unity |
| Language | C# |
| UI | Unity UI Toolkit (UI Document, UXML, USS) |
| AI | PID controllers for enemy movement and shield management |
| Input | Keyboard and mouse |

---

## ⚙️ Getting Started

### Requirements
- [Unity Hub](https://unity.com/download) and the Unity editor version listed in `ProjectSettings/ProjectVersion.txt`
- [Git](https://git-scm.com/)

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/mohameddhussien/project-hail-mary
   ```
2. Open **Unity Hub**, click **Add** → **Add project from disk**, and select the cloned folder.
3. Open the project with the editor version from `ProjectSettings/ProjectVersion.txt`. If it isn't installed, Unity Hub will offer to install it.
4. Wait for Unity to finish importing. The first open can take several minutes because Unity regenerates the `Library` folder, which isn't stored in the repo.
5. Open the Game menu scene (in `Assets/_project/Scenes`) and press **Play** to run the game from the start.

### Developing
- The game's scripts, scenes, prefabs and UI files are in `Assets/`. Open any scene from the **Project** window to edit it.
- To test a single scene, open it and press **Play**. The full game flow starts from the main menu scene.


