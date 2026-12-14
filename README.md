# 🛹 SkateSlash (4.6)

![Project icon](icon.svg)

> **SkateSlash** is a 2D action runner built with **Godot 4.6**: you automatically advance through a tilemap level, deal with enemies, jump to score points, and use the *flow* meter to speed up before reaching the finish line.

## 🎮 Controls

| Action | Key(s) |
| --- | --- |
| Start the game | **Start** button in the HUD |
| Jump | `Space` / `↑` |
| Activate *flow* (with 5 charged points) | `F` |

## ✨ Mechanics

- **Automatic movement:** the character runs to the right at 250 px/s; the jump has an initial velocity of -250.
- **Score:** each jump adds 1 point (`Score: N`).
- **Flow meter:** every change to the score charges 1 segment of the meter (up to 5). With 5 segments, `F` raises the speed to 500 px/s for 1.5 seconds and then returns to 250.
- **Combat:** the player starts with 100 health and deals 10 damage per hit. Enemies (`mob`) have 100 health and deal 50 damage; after being hit, their hitbox is briefly disabled to prevent double damage.
- **Enemies:** they patrol about 100 px at 25 px/s and chase the player at 150 px/s when they detect them. They disappear when they leave the screen or die.
- **HUD:** health bar, score and flow meter, plus the start/end message.
- **End of game:** reaching the `end_point` shows *"YAYY YOU ARRIVED"*; losing all health or falling below the screen shows *"BOOYAAAAA"*. In both cases the scene reloads automatically after a few seconds.

## 📁 Project structure

```text
.
├── project.godot              # Configuration (Godot 4.6, Forward Plus, Jolt Physics)
├── icon.svg                   # Project icon
├── scenes/
│   ├── main.tscn              # Main scene: player, TileMaps, enemies, finish line and HUD
│   ├── player.tscn            # Player
│   ├── mob.tscn               # Enemy
│   ├── hud.tscn               # Interface (message and start button)
│   ├── health_bar.tscn        # Health bar
│   ├── flow_meter.tscn        # Flow meter
│   ├── score.tscn             # Score
│   ├── end_point.tscn         # Finish area
│   └── border.tscn            # Level borders
└── assets/
    ├── scripts/               # GDScript logic (player, mob, hud, main, score, etc.)
    ├── sprites/               # Sprites and art packs (some as .zip files)
    └── tilemap/Final/         # Tileset and level background
```

## ▶️ How to run

1. Install **Godot 4.6** (the project is configured with `config/features = 4.6`).
2. Open `project.godot` from Godot's project manager.
3. Press **F5** or the play button (▶).
4. Press **Start** in the HUD to begin.

There are no extra dependencies or build steps.

## 🎨 Art credits

The graphic assets in `assets/sprites` and `assets/tilemap` come from external art packs, including *FreeKnight_v1*, *Health Bar Asset Pack 2* by Adwit Rahman, *UI BARS*, *sample (idle & walk)* and the *Final* tileset. Check the license of each pack before redistributing them.

## 📝 Notes

- The `left` and `right` actions are defined in `project.godot`, but horizontal movement is assigned directly in `player.gd` (`velocity.x = SPEED`), so the character moves forward on its own.
- The game starts paused and resumes when **Start** is pressed (`get_tree().paused = false`).
