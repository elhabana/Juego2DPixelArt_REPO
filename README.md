# Dragon Escape

2D pixel art platformer made with **Unity 6**. You are a little dinosaur: jump between ruins, collect the gems in each level and beat the final boss.

![Dragon Escape: the green dinosaur among stone platforms, with a gem on the right](docs/cover.webp)

> The latest version of the game is in the [`ProyectoGrupal_FaseDesarrollo`](https://github.com/elhabana/Juego2DPixelArt_REPO/tree/ProyectoGrupal_FaseDesarrollo) branch.

## What it does

- **Four levels:** each one built with tilemaps by a different member of the team.
- **Collect the gems:** the exit coin appears when you have the seven gems of the level.
- **Three lives:** fire costs you one and sends you back to the start of the level.
- **Final boss:** it attacks when you get close, and you beat it by shooting fireballs.
- **Falling platforms:** they drop when you step on them and come back a moment later.
- **Menus:** main menu, pause, options with volume and full screen.

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | A / D or arrow keys | Left stick |
| Jump | Space | South button |
| Shoot | F | |
| Pause | Esc | |

## Code

All in [`Assets/Scripts`](https://github.com/elhabana/Juego2DPixelArt_REPO/tree/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts):

| Script | Role |
|---|---|
| [`PlayerController`](https://github.com/elhabana/Juego2DPixelArt_REPO/blob/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts/PlayerController.cs) | Movement, jump, shooting and lives |
| [`BossScript`](https://github.com/elhabana/Juego2DPixelArt_REPO/blob/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts/BossScript.cs) | Boss detection, attacks and life |
| [`PointsSystem`](https://github.com/elhabana/Juego2DPixelArt_REPO/blob/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts/PointsSystem.cs) | Gems and exit coin |
| [`falliingplatform`](https://github.com/elhabana/Juego2DPixelArt_REPO/blob/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts/falliingplatform.cs) | Platforms that fall and come back |
| [`AudioManager`](https://github.com/elhabana/Juego2DPixelArt_REPO/blob/ProyectoGrupal_FaseDesarrollo/Juego2DPixelArt_Proyecto/Assets/Scripts/AudioManager.cs) | Music and sound effects |

## Open the project

1. Install [Git LFS](https://git-lfs.com), needed to download the images, sounds and scenes.
2. Clone the branch with the game: `git clone -b ProyectoGrupal_FaseDesarrollo https://github.com/elhabana/Juego2DPixelArt_REPO.git`
3. Open the `Juego2DPixelArt_Proyecto` folder with Unity **6000.2.10f1**.
4. Open `Assets/Scenes/MainMenu.unity` and press Play.

## Credits

Academic project by [@elhabana](https://github.com/elhabana), [@marqu3na](https://github.com/marqu3na), [@BREADfox27](https://github.com/BREADfox27) and [@LepusSatani](https://github.com/LepusSatani).

It uses third-party art, fonts and sounds, including "The Sicko Gecko" by Clement Panchout.
