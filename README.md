# SwapAndJump
Small platformer 2D game prototype to test different algorithms of swaping levels

# Plan
-Use coib and raylib
- Add a fixed timestep loop with a scale variable to add a bullet time effect on swaping later.

# Tile grid and plaeyr controller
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
- WFC: using wave function collapse alg

