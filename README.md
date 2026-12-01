# SwapAndJump
Small platformer 2D game prototype to test different algorithms of swaping levels

# Plan
- Use coib and raylib
- Add a fixed timestep loop with a scale variable to add a bullet time effect on swaping later.

# Tile grid and player controller
-Collision against a tile grid, easier to start with, could refine later
-Coyote time, jump buffering, variable jump height, and a faster fall.

# Camera and open map
-The camera will follow the player in both direction. Track death under a threshold line under the current region, plus distance and time alive.

# Swap on hand-made layouts
- Implement the states: playing , bullet time, swap, death, restart
- Test overlap at the swap and add a push out of the screen animation, + a falling death.

# Preview and controls
- Several outlined preview, with keys to cycle and lock one, if nothing locked pick the preview shown at the end of timer.
- Add a timer display

# Bullet time
- Time scale ramps down in the final second before a swap, with audio and vfx. the timer keeps running at real time.

# Layout generator
- Random : Random dispistion of tiles or group of tiles, just not on the player itself
- Target-Path: Random disposition of tiles that "follows" a path line between player and target
- WFC: Tileset and adjancy rules , weights, restarts with the next seed on contradiction.
- Generate region around the player , add debug keys to show tile probabilities and restart counts
# Layout types
- Weight presets for layout types, including a rare surprise layout with a floor below death threshold.
- Difficulty: shrinks the timer from 5 sec towards its minimum and make layout sparser as the run goes.
# Game loop
- Title screen, death screen with time and distance, instant restart, high score, and a daily seed.

# Polish
- Sprites and animations, pop-in and out effect for platforms, particles, sound, music that speed up as the timer shrinks, lightinn effects
- Add platform type and variation: sliding platforms, bumping platform, portals, and other ideas..
- make the platforms persist per region
- add powerups : super jump, refresh a layout, extra time, extra life etc..

# 11 Release
- Builds for windows linux and wasm
  

