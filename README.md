# Flappy Bird (Unity 2D)

A classic 2D arcade-style game built using Unity. Take control of the bird, flap your wings, and navigate through the endless maze of incoming green pipes to score points!

## Gameplay Mechanics & How It Works

*   **Flapping (Movement):** 
    *   Press the **Spacebar** to flap and propel the bird upwards.
    *   The bird is influenced by Unity's 2D physics engine (gravity pulls it down continuously).
*   **Obstacles (Pipes):**
    *   Pipes spawn dynamically on the right side of the screen at a set interval (every 2 seconds) and glide to the left.
    *   Each pair of pipes is spawned with a random height offset, creating varying gap locations for the player to pass through.
    *   Pipes are automatically destroyed once they move past the left edge of the screen (death zone) to optimize memory.
*   **Scoring:**
    *   Successfully flying through the gap between a pair of pipes triggers the scoring zone, adding **+1** to your score.
*   **Game Over:**
    *   If the bird collides with any pipe or the boundaries, the game ends instantly, displaying the Game Over screen where you can restart.

## Project Structure (Key Scripts)

*   `BirdsScrips.cs` - Handles the bird's physics, jumping mechanics on Spacebar press, and detection of collisions to trigger a game over.
*   `PipeSpawnScript.cs` - Manages spawning pipes at regular intervals with randomized heights.
*   `PipeMoveScript.cs` - Moves the pipes leftwards across the screen and destroys them once out of bounds.
*   `PipeMidleScript.cs` - Detects when the bird passes through the gap and triggers score addition.
*   `LogicScript.cs` - Manages UI, score tracking, and game states (Restart / Game Over).
