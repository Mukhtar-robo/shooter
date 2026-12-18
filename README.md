## Game concept

**[Mukhtar’s Shooter]** is a fast-paced action shooter. Across five distinct levels, the player aims and shoots at waves of enemies that move at both fast and slow speeds to dodge incoming fire. The player's goal is to eliminate every enemy in each stage and survive all five levels.





## Current progress

- [✅] Player movement and shooting mechanics

- [✅] Five playable levels with varying numbers of enemies in each level

- [✅] Enemy movement behavior featuring both fast and slow enemy speeds

- [✅] Sound effects and music (partially working: shooting sound plays, background music and hit sounds are not added yet)

- [✅] Main menu, pause screen, and score/health UI counters





## Prototype screenshots



<img width="1710" height="1107" alt="Screenshot 2026-12-18 at 07 57 09" src="https://github.com/user-attachments/assets/a6210bee-37bd-4ddd-8b86-8c3e921a5e08" />


*The player aiming at slow- and fast-moving enemies in the first level.*



<img width="1710" height="1107" alt="Screenshot 2026-12-18 at 07 56 51" src="https://github.com/user-attachments/assets/05db6189-85f2-44f4-a532-1959ea2e27d6" />


*A higher-difficulty level with a larger crowd of enemies moving at mixed speeds.*







## How one feature works

* **Working feature:** Variable Enemy Speed System

* **File path & script/function:** `[Assets/Scripts/EnemyController.cs]` — `Update()` function inside the `EnemyController` component *(укажи свой реальный путь к файлу и название скрипта)*

* **What triggers it:** It triggers automatically as soon as an enemy spawns into the level.

* **How it works & what the player sees:** Each enemy has a `speed` variable set either to a low value (slow enemy) or a high value (fast enemy). Every frame, the script moves the enemy toward the player or along its path using that speed. On screen, the player sees slow enemies advancing steadily while fast enemies dart quickly, forcing the player to adjust their aim and target priority.

* **Predicted effect of one change:** If I increase the `speed` value of the fast enemies by 50%, they will reach the player much faster and become harder to hit, making the later levels significantly more difficult.











## Semester 2 roadmap



| Feature | Description | Priority |

| :--- | :--- | :--- |

| Final Boss Fight | Add a powerful boss enemy at the end of Level 5 with unique attack patterns. | High |

| Weapon Upgrades | Allow the player to unlock faster firing weapons or spread shots between levels. | High |

| UI & HUD System | Add a health bar, ammo counter, start menu, and game-over screen. | Medium |

| Visual & Audio Effects | Add muzzle flashes, explosion animations, hit particles, and background music. | Medium |

| Difficulty Selection | Add Easy, Normal, and Hard modes that adjust enemy speed and spawn count. | Low |<img width="1710" height="1107" alt="Screenshot 2026-12-18 at 07 57 09" src="https://github.com/user-attachments/assets/1d8b67c8-ff43-4518-bdea-f7dc3d88f109" />
