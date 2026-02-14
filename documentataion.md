# Monkey D Rush - Game Documentation

## Project Overview
Monkey D Rush is a 2D endless runner game built with Pygame, inspired by One Piece anime. The player controls a hero character that must collect falling bananas while avoiding ground and flying enemies. The game features progressive difficulty with "Gear" transformations at specific score milestones.

## Game Mechanics

### Core Gameplay
- Player controls a hero character that can move left/right and jump
- Collect falling bananas to increase score
- Avoid enemies (lion on ground, bird in air)
- Game ends on collision with enemies (unless protected by aura)
- Progressive difficulty through "Gear" transformations

### Controls
- **Arrow Keys (Left/Right)**: Move character horizontally
- **Spacebar**: Jump
- **Escape**: Pause/Unpause game

### Scoring System
- +1 point per banana collected
- Sound effect plays every 10 points
- Gear transformations at scores: 15, 25, 35
- Aura activation every 100 points

## Game Features

### Gear Transformations
The game has 4 gear levels that change visuals and enemies:

1. **Gear 1** (Start - Score 0-14)
   - Hero: Hero_gear1.png
   - Enemy: Lion
   - Background: back_gear1.jpg

2. **Gear 2** (Score 15+)
   - Hero: Hero_gear2.png
   - Enemy: Hippo
   - Background: back_gear2.jpg
   - Bird enemy activates

3. **Gear 3** (Score 25+)
   - Hero: Hero_gear3.png
   - Enemy: Bear
   - Background: back_gear3.jpg

4. **Gear 4** (Score 35+)
   - Hero: Hero_gear4.png
   - Enemy: Gorilla
   - Background: back_gear4.jpg

### Aura System
- **Activation**: Automatically at every 100 points OR by collecting Devil Fruit
- **Duration**: 5 seconds (300 frames at 60 FPS)
- **Effect**: Golden glowing aura with pulsing animation
- **Power**: Kills enemies on contact instead of dying
- **Visual**: Multi-layered golden glow effect around hero

### Collectibles

#### Bananas (Primary)
- 4 bananas spawn simultaneously
- Fall from top of screen at random X positions
- Random fall speed (1-5 pixels/frame)
- Respawn at top when collected or when leaving screen

#### Devil Fruit (Rare)
- Very low spawn chance (0.01% per frame)
- Falls from top like bananas
- Activates aura power when collected
- Only one can exist at a time

## Technical Architecture

### File Structure
```
main_game.py      - Main game loop and logic
Banana.py         - Banana collectible class
fruit.py          - Devil Fruit collectible class
Pic/              - Image assets folder
Sounds/           - Audio assets folder
```

### Class Definitions

#### Banana Class (Banana.py)
```
Properties:
- image: Loaded from "Pic/Food.png", scaled to 100x100
- rect: Collision rectangle
- screen_width, screen_height: Screen boundaries
- vitesse: Random fall speed (1-5)

Methods:
- __init__(image, screen_width, screen_height): Initialize banana
- reset_position(): Spawn at random X, top of screen
- deplace(): Move banana downward, respawn if off-screen
- affiche(fenetre): Draw banana on screen
- collision(targetRect): Check collision with target
```

#### fruit Class (fruit.py)
```
Properties:
- image: Loaded from "Pic/Devil_fruit.png", scaled to 50x50
- rect: Collision rectangle
- screen_width, screen_height: Screen boundaries
- vitesse: Random fall speed (1-5)

Methods:
- __init__(image, screen_width, screen_height): Initialize fruit
- reset_position(): Spawn at random X, top of screen
- deplace(): Move fruit downward, respawn if off-screen
- affiche(fenetre): Draw fruit on screen
- collision(targetRect): Check collision with target
```

### Main Game Variables

#### Display
- WIDTH: 640 pixels
- HEIGHT: 480 pixels
- FPS: 60 frames per second

#### Physics
- jump_speed: 20 (initial upward velocity)
- gravity: 1 (acceleration downward)
- enemy_speed: Random 2-6 pixels/frame
- enemy1_speed: Random 2-4 pixels/frame (bird)

#### Game State
- score: Current player score
- is_jumping: Boolean for jump state
- paused: Boolean for pause state
- game_over: Boolean for game over state
- bird_active: Boolean (activates at Gear 2)
- aura_active: Boolean for aura power state
- devil_fruit_active: Boolean for devil fruit existence

## Audio Assets

### Music
- African Safari Music.mp3 - Background music (loops infinitely)

### Sound Effects
- score-sound.mp3 - Plays every 10 points
- gear-second.mp3 - Gear 2 transformation
- gear-third.mp3 - Gear 3 transformation
- gear-fourth.mp3 - Gear 4 transformation
- Aura.mp3 - Aura activation
- gameover_laugh.mp3 - Death by bird
- gameover_laugh2.mp3 - Death by lion

## Visual Assets

### Backgrounds
- back_gear1.jpg through back_gear4.jpg

### Characters
- Hero_gear1.png through Hero_gear4.png (100x100)
- lion.png (180x100)
- Bird.png (100x100)
- Hippo_gear.png (160x100)
- Bearr_gear.png (180x100)
- Gorilla_gear.png (190x100)

### Collectibles
- Food.png - Banana sprite (100x100)
- Devil_fruit.png - Devil fruit sprite (50x50)

## Collision System

### Collision Detection
- Uses inflated rectangles for more forgiving hitboxes
- inflate(-30, -30) reduces collision box by 30 pixels on each side
- Separate collision checks for lion and bird

### Collision Outcomes
- **Banana + Hero**: +1 score, banana respawns
- **Devil Fruit + Hero**: Aura activates, fruit disappears
- **Enemy + Hero (no aura)**: Game over
- **Enemy + Hero (with aura)**: Enemy respawns, hero survives

## Game States

### Playing
- Normal gameplay with all mechanics active
- Music playing, enemies moving, collectibles falling

### Paused
- Press Escape to toggle
- Semi-transparent black overlay
- "PAUSED" text displayed
- Music paused, all movement frozen
- Cannot pause during game over

### Game Over
- Triggered by enemy collision without aura
- Black screen with white text
- Displays "GAME OVER" and final score
- All music and sounds stop except death sound
- No restart option (must close and reopen)

## Performance Considerations
- Game runs at locked 60 FPS
- All images loaded once at startup
- Sounds loaded once (not in game loop)
- Efficient collision detection with inflated rectangles
- Minimal object creation during gameplay

## Known Limitations
- No restart button after game over
- Devil fruit spawn is purely random (no guaranteed spawn)
- Bird enemy cannot be avoided once activated (no deactivation)
- No difficulty scaling beyond Gear 4
- No high score persistence

## Future Enhancement Ideas
- Add restart functionality
- Implement high score system with file persistence
- Add more enemy types and patterns
- Create power-up variety beyond aura
- Add difficulty scaling after Gear 4
- Implement combo system for consecutive collections
- Add visual effects for gear transformations