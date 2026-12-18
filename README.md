# Sky Rocket Java Force

A Java space shooter that uses lists, stacks and hash tables to explore data structures in a game.

## Start here

[Open `game`](game)

Follow how the game uses lists, stacks and hash tables. Check the leaderboard file separately from the game source.

## Opening the game in an IDE

1. Use JDK 17 or newer and set the outer [game](game) directory as the source root. The entry point is [game.main.Main](game/game/main/Main.java). Setting the inner `game/game` folder as the source root breaks the package layout.
2. Add compatible VLCJ and JNA dependencies to the classpath. Check [Library](game/game/Library) for the versions used by this project. Install VLC with an architecture matching the JVM for native playback.
3. Include the outer `game` directory on the runtime classpath so the class loader can find media. Launch `game.main.Main` from the project root.

### If playback fails

Check that the runtime resource paths retain their exact case. The intro uses `game/image/History.mp4`, defeat uses `game/image/End_Game.mp4` and victory uses `game/image/menang.mp4`. Sound effects belong under `game/obj/sound/`. Rebuild from source instead of relying on previously compiled files in `out/`.

<details>
<summary>Original project documentation</summary>

# 🚀 SKY ROCKET: JAVA FORCE

![Java](https://img.shields.io/badge/Java-17-orange)
![Platform](https://img.shields.io/badge/Platform-Desktop-blue)
![IDE](https://img.shields.io/badge/IDE-IntelliJ_IDEA-red)
![License](https://img.shields.io/badge/License-Educational-green)

A 2D space shooter game developed using **Java** as a Data Structures course project at **Astra Polytechnic**.

The game demonstrates Object-Oriented Programming (OOP) principles and practical implementation of various data structures through an interactive desktop game.

---

# 🎮 Features

- 🚀 Player spaceship movement
- 🔫 Shooting system
- 👾 Random enemy rockets
- ❤️ Health System
- 💚 Health Pack pickup
- 💥 Explosion animation
- 🎵 Background music & sound effects
- 🎬 Intro, Victory, and Game Over videos
- 🏆 Leaderboard system
- 🌌 Dynamic game backgrounds
- 📈 Multiple difficulty levels
- ⚡ Smooth game loop

---

# 📚 Concepts Implemented

- Object-Oriented Programming (OOP)
- Java Swing GUI
- Event Handling
- Collision Detection
- Game Loop
- Animation
- Audio Processing
- Video Playback (VLCJ)

---

# 🧩 Data Structures

This project applies several Data Structure concepts including:

- ArrayList
- Stack
- Hashtable

---

# 🛠️ Tech Stack

- Java
- Java Swing
- Java AWT
- IntelliJ IDEA
- VLCJ
- JNA

---

# 📂 Project Structure

```
game/
│
├── component/
│   ├── PanelGame.java
│   ├── PanelMenu.java
│   ├── VideoPlayer.java
│   ├── PlayerScore.java
│   └── Key.java
│
├── obj/
│   ├── Player.java
│   ├── Rocket.java
│   ├── Bullet.java
│   ├── HealthPack.java
│   ├── HP.java
│   ├── Effect.java
│   └── sound/
│
├── image/
│   ├── Backgrounds
│   ├── Plane
│   ├── Rocket
│   ├── Health Pack
│   ├── Videos
│   └── UI Assets
│
├── main/
│   └── Main.java
│
└── Library/
```

---

# ▶️ How to Run

## Requirements

- Java JDK 17+
- IntelliJ IDEA
- VLC Media Player (required by VLCJ)

Clone repository

```bash
git clone https://github.com/gumelarakhirul/SkyRocket-Java-Force.git
```

Open using IntelliJ IDEA

Run

```
Main.java
```

---

# 📸 Screenshots

## Main Menu

<img width="519" height="287" alt="image" src="https://github.com/user-attachments/assets/a473be71-b9a9-4472-b122-576761e985af" />

## Gameplay

<img width="566" height="302" alt="image" src="https://github.com/user-attachments/assets/7ab94fef-b83a-4e18-90cb-69ad2bce3751" />

## Tampilan Kemenangan
<img width="602" height="323" alt="image" src="https://github.com/user-attachments/assets/f018b36c-de52-4f2e-82c6-4f4862ffa5b1" />

## Tampilan Game Over
<img width="613" height="318" alt="image" src="https://github.com/user-attachments/assets/db977466-000f-422c-9402-b8115e061254" />

## Leaderboard
<img width="564" height="311" alt="image" src="https://github.com/user-attachments/assets/0d9b2047-82c1-450a-883a-7a2ff4f816cf" />


# 📄 License

This project was developed for educational purposes.

</details>
