# ☄️ One in the Void
**UM Game Jam 2026 Submission**

[![GitHub Repository](https://img.shields.io/badge/GitHub-Minhen96%2FOne--in--the--void-181717?logo=github)](https://github.com/Minhen96/One-in-the-void)

> "Integral hull breach. Navigation failure. You are alone, you are adrift, and you are losing control."

**One in the Void** is a high-octane 3D space survival game where survival isn't just about shooting rocks—it's about fighting against your own failing machine.

---

## 📸 Screenshots

|                                                   Story Intro                                                   |                                                   Main Menu                                                   |
| :-------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------: |
| <img src="https://github.com/user-attachments/assets/5ef5c44c-0a34-4857-ad1d-1050bc555e93" alt="Story Intro" /> | <img src="https://github.com/user-attachments/assets/85fa5dc7-cdce-4b13-9ce3-005b60d6f922" alt="Main Menu" /> |

|                                                   Spaceship Selection                                                   |                                                   Gameplay Action                                                   |
| :---------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------: |
| <img src="https://github.com/user-attachments/assets/7fef0497-475b-455b-bd02-0b814731293e" alt="Spaceship Selection" /> | <img src="https://github.com/user-attachments/assets/122aa03b-7b05-43ea-8f7b-b0e48029f7c0" alt="Gameplay Action" /> |

---

## 🕹️ The Hook: "Losing Control"
In this game, the theme is woven directly into the core mechanics. As your ship takes damage from the relentless meteorite field, it begins to malfunction:
- **Drift**: Your stabilizers fail, causing the ship to pull in random directions.
- **Control Inversion**: Impact shocks may temporarily reverse your steering.
- **Engine Stutters**: Power outages cause your thrusters to unpredictably cut out, ignoring pilot input.

---

## 🏆 Special Challenges
We have implemented both optional game jam challenges:

### 1. 🤖 GLITCH-E (The Chaos Buddy)
A small, malfunctioning navigation drone that orbits your ship. GLITCH-E is technically "on your side," but its corrupted AI makes it unpredictable:
- **Helper Mode**: It will occasionally zap nearby meteorites with its plasma beam.
- **Chaos Mode**: It may accidentally shoot toward you, adding interference to your path!

### 2. 🗣️ Silly Voice Mode
Enabled via the **Main Menu toggle**, this mode replaces core sound effects with body/voice-generated SFX to meet the optional jam requirement.

---

## 🎮 Controls
| Action              | Keys                        |
| :------------------ | :-------------------------- |
| **Move up/down**    | `W` / `S` or arrows         |
| **Move left/right** | `A` / `D` or arrows         |
| **Shoot rifle**     | `Space` (hold to auto-fire) |
| **Shoot rocket**    | `R` (splash damage)         |
| **Special Skill**   | `Q`                         |
| **Pause**           | `Esc` or `Enter`            |

---

## 📊 Level Progress & Flow
Your mission follows a strict combat deployment path:
- **Main Menu** → `Start` | `Quit`
- **Level Select** → `Beginner` | `Intermediate` | `Hard`
- **Gameplay** → survive the course without running out of health

| Level            | Max Hits | Course Length | Spawn Interval | Meteor Speed |
| :--------------- | :------- | :------------ | :------------- | :----------- |
| **Beginner**     | 8        | 50m           | 1.1 s          | 11 u/s       |
| **Intermediate** | 5        | 80m           | 0.65 s         | 17 u/s       |
| **Hard**         | 3        | 120m          | 0.4 s          | 24 u/s       |

---

## 📂 Project Structure
```
one_in_the_void/
├── project.godot
├── scenes/
│   ├── main_menu.tscn       # Game entry point
│   ├── level_select.tscn
│   ├── gameplay.tscn        # Main spawner + HUD
│   ├── player.tscn          # Ship movement + malfunctions
│   ├── chaos_buddy.tscn     # The special challenge drone
│   └── victory.tscn
└── scripts/
    ├── game_state.gd        # Difficulty & Progression (Autoload)
    ├── player.gd            # Malfunction logic & movement
    └── chaos_buddy.gd       # Unpredictable drone AI
```

---

## 🚀 Technical Disclosures & Credits
This project was built during the UM Game Jam 2026 using **Godot 4.3 (Jolt Physics)**.

### **AI Usage Disclosure**
- **Coding**: Antigravity AI assisted with 3D physics integration, multi-viewport hangar rendering, and the "Silly Mode" remapping architecture.
- **Art**: The cinematic portrait of **Commander Yao** in the intro dialogue was generated via AI.

### **External Assets**
- **3D Ships & Rockets**: 'Battle-SpaceShip' & 'Missiles Pack' by **AurynSky**.
- **Meteorites**: 'LowPoly RockStones' by **Slaviandr**.
- **Planets**: '3D Planet Generator' by **naejimer**.
- **Music**: 'Outer Space Pack' collection.
