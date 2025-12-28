# realski
# SAS SKI

### A Chill, Flow-First Roguelike Snow Game

A browser-based downhill ski & snowboard game built with **Three.js**, focused on **flow, speed, and playful chaos** rather than strict realism. SAS Ski blends **minimalistic arcade controls**, **satisfying carving**, and **roguelike-style progression loops** into a relaxed but endlessly replayable snow experience.

This is not a simulator.  
This is a vibe.

---

## Vision (Read This First)

**SAS Ski aims to become a chillaxed, minimalist, roguelike snow game** you can pick up for 30 seconds or lose an hour in.

Think:
- Flow state skiing
- Speed without punishment
- Failure as comedy
- Endless downhill runs with escalating chaos
- "One more run" energy

The long-term vision is an **infinite downhill loop** where:
- Levels remix themselves each run
- Difficulty ramps organically
- Players unlock new boards, modifiers, and visual styles
- Mastery comes from feel, not memorization

The game should feel:
- Relaxing at low speed
- Focused and rhythmic at mid speed
- Wild, floaty, and absurd at high speed

---

## Project Overview

**SAS Ski** is a free-ski / free-ride game where players descend procedurally generated slopes using intuitive carving controls. You can:
- Flow between turns
- Chase speed
- Explore forests
- Opt into slalom races
- Collect coins (Pac-Man energy)
- Upgrade gear
- Crash gloriously

The architecture is **modular by design**, making it easy to add new mechanics, boards, biomes, and progression systems without turning the codebase into a snowball.

## Core Design Philosophy

**Flow Over Realism** - Game feel and player enjoyment take precedence over physical accuracy

**Never Punish Speed** - Higher speeds are rewarded, never penalized

**Never Punish Carving** - Clean carving provides speed bonuses and visual rewards

**Camera Stability** - Smooth, predictable camera behavior with no underground clipping

**Slope-Relative Mathematics** - All positioning and rotation calculated relative to current slope angle

**Death as Comedy** - Deaths are humorous, rewarding events that don't break player flow

## Project Structure

```
/sas-ski
├── index.html              # HTML shell and UI elements
├── README.md               # This file
├── constants.js            # All game configuration and tunables
├── main.js                 # Initialization and animation loop
├── game.js                 # Game state management
├── levels.js               # Slope angle and progression
├── physics.js              # Movement, gravity, friction, collisions
├── camera.js               # Camera positioning (slope-relative)
├── graphics.js             # Scene, rendering, visual objects
├── effects.js              # Particle systems, trails, spray
├── characters.js           # Player character and cosmetics
├── input.js                # Keyboard and touch controls
├── ice.js                  # Ice zone system
├── gates.js                # Slalom gate generation
├── bumps.js                # Terrain bump system
├── coins.js                # Coin collection patterns
├── race.js                 # Optional race timing
├── shop.js                 # Equipment upgrade system
├── powerups.js             # Bonuses and collectibles
├── npcs.js                 # Slow skier obstacles
├── skiers.js               # Ski school groups
├── snowfall.js             # Atmospheric snow particles
└── boards.js               # Board type system (future)
```

## Key Features

### Core Mechanics

**Carving Physics** - Authentic ski carving with 16-meter sidecut radius, edge angle dynamics, and velocity-based turn radius

**Terrain System** - Three bump sizes (small, medium, large) that reward speed with higher jumps or deflect slower riders

**Visual Feedback** - Dynamic trail colors (green for acceleration, red for deceleration), board color changes, and carve glow effects

**Tree Physics** - Trees act as "pinball bumpers," bouncing players at 60% impact speed with randomized angles

### Progression Systems

**Five Levels** - Progressive difficulty from "Chill Flow" to "Red Space" with increasing slope angles and challenges

**Coin Economy** - Pac-Man inspired coin patterns (lines, arcs, drills, forest trails) with 80+ patterns across the course

**Gift Shop** - Between-level upgrades including Board Wax (speed), Sharp Edges (carving), Big Mittens (pickup radius), and vanity items

**Per-Level High Scores** - Track best performance on each level individually

### Optional Racing

**Skill-Aware Courses** - 40-gate slalom courses with level-based difficulty (3x wider gates at Level 1)

**Medal System** - Gold, silver, and bronze times with coin rewards

**Penalties** - Missed gates add 5 seconds and drop medal tier

**Opt-In Design** - Racing only activates when passing through first gate; can free-ski instead

### World Features

**300m Wide Playable Area** - Expanded 3x from original for breathing room

**Forest Exploration** - Risk/reward system with coin multipliers (2.5x in forest)

**Ice Zones** - Reduced friction and turn resistance with acceleration bonus

**Special Level 3** - "Forest Chaos" with 95% forest coverage and narrow piste remnants

## Critical Technical Solutions

### Camera Underground Fix

The camera system was completely rewritten to prevent underground clipping:

```javascript
// Camera Y is ALWAYS calculated relative to slope
const slopeHeightAtCamera = getSlopeHeight(cameraZ, level);
const targetY = slopeHeightAtCamera + CAMERA.Y_OFFSET_FROM_SLOPE;
camera.position.y = Math.max(targetY, minSafeY);
```

Key principles:
- No incremental positioning
- Never follows board mesh directly
- Always uses getSlopeHeight() function
- Safety checks prevent minimum height violations

### Absolute Rotation Updates

Board rotation is set absolutely each frame, never accumulated:

```javascript
playerMesh.rotation.x = slopeAngle;     // Pitch (slope alignment)
playerMesh.rotation.y = player.yaw;     // Turn direction
playerMesh.rotation.z = player.actualTilt; // Edge angle
```

### Slope-Relative Everything

All objects update their Y position and rotation based on current slope:

```javascript
const level = state.currentLevel;
const slopeAngle = getEffectiveSlopeAngle(objectZ, level);
const y = getSlopeHeight(objectZ, level);
object.position.y = y;
object.rotation.x = slopeAngle;
```

## Configuration System

All game parameters are exposed in `constants.js` for easy tuning:

**DEBUG_FEATURES** - Toggle any system on/off for debugging  
**PHYSICS** - Gravity, friction, air drag  
**CARVING** - Edge angles, speed bonuses, thresholds  
**ICE** - Friction multiplier, turn resistance, acceleration  
**TREE_PHYSICS** - Bounce strength, collision radius, lateral push  
**COINS** - Pattern types, spawn distance, density  
**RACE** - Gate count, time goals, penalties, rewards  
**SHOP** - Item costs, effects, level caps  
**CAMERA** - FOV, distance, roll strength, offsets  

## Controls

**Keyboard:**
- A/D - Turn left/right
- W/S - Edge up/down
- Space/Enter - Restart after death

**Touch/Mouse:**
- Drag horizontally - Turn
- Drag vertically - Edge control
- Release - Return to flat

**Gameplay:**
- Higher speed increases turn rate
- Edge angle affects turn radius
- Carving at speed provides acceleration boost
- Ice reduces control but increases gravity

## Visual Systems

**Snow Trails** - Continuous ribbons showing carve lines vs skid marks  
**Spray Particles** - Edge spray intensity based on carve pressure  
**Track Colors** - Green (accelerating), red (braking), gray (neutral)  
**Board Colors** - White to green to gold gradient during flow states  
**Guidance Lines** - Subtle white lines every 2m showing downhill direction  
**Snowfall** - Camera-attached atmospheric particles  

## Scoring

**Distance** - Meters traveled downhill  
**Gates** - +10 points per gate in race mode  
**Coins** - Currency for shop purchases  
**Airtime** - +10 points per second  
**Rotation** - +1 point per 10 degrees  
**Obstacles** - +5 points per hit (stylish chaos)  
**Per-Level Best** - Individual high score tracking  

## Happy Death System

Deaths trigger humorous messages and rewards:

- Tree Hug - "The forest embraces you" (+50 points)
- Speed Overdose - "Too fast for this dimension" (+100 points)
- Powder Heaven - "So cozy down here" (+30 points)
- Ego Death Spiral - "One with the mountain" (+75 points)
- Pizza Coma - "Deliciously stuck" (+20 points)

First-time deaths unlock cosmetic badges and award double points.

## Performance Optimizations

**Object Pooling** - Ground lines reused rather than created/destroyed  
**Tree Recycling** - Trees repositioned when behind player  
**Particle Limits** - Max 200 trails, 300 spray particles with overflow cleanup  
**Spatial Culling** - Distance-based rendering for effects  
**Event-Based Updates** - Systems only update when game is active  

## Development Guidelines

**Module Separation** - Each system in its own file with clear responsibilities  
**No Incremental Transforms** - Always set absolute positions/rotations  
**Slope-Relative Math** - Calculate relative to slope, not world space  
**Debug First** - Feature toggles and color coding for rapid debugging  
**Const for Tunables** - All magic numbers in constants.js  
**Event Communication** - Custom events for cross-module coordination  

## Running the Game

Serve with any static HTTP server:

```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Open `http://localhost:8000` in a modern browser (Chrome, Firefox, Safari, Edge).

## Technical Requirements

**Browser:** Modern browser with WebGL support  
**Library:** Three.js r128 (loaded from CDN)  
**JavaScript:** ES6 modules (type="module")  
**Resolution:** Responsive, tested on desktop and mobile  

## Known Limitations

**Mobile Performance** - May struggle on older devices due to particle count  
**Network Required** - Three.js loaded from CDN  
**Save System** - Score and upgrades reset on page refresh (no persistence yet)  
**Audio** - System designed but not implemented  

## Future Expansion

**Aerial Tricks** - Continuous rotation scoring, landing bonuses  
**Roguelike Loops** - Level 5 wraps to Level 1 with increased difficulty  
**Achievement System** - Unlock perks through gameplay milestones  
**Meta Progression** - Persistent upgrades across sessions  
**Audio Implementation** - Carve whoosh, wind, collisions, music  
**Board Types** - Different boards with unique stats (carving, speed, freestyle)  
**Multiplayer** - Ghost racing against other players' runs  

## Code Style

- ES6 modules with explicit imports
- Descriptive variable and function names
- Comments on critical sections and complex math
- Consistent formatting (4-space indentation)
- No global variables except window.gameCamera

## Key Learnings

**What Works:**
- Slope-relative camera positioning
- Absolute rotation updates each frame
- Bouncy tree collision physics
- Rewarding death system
- Clear module separation
- Pac-Man coin density

**What Doesn't Work:**
- Incremental camera Y positioning
- Accumulated rotations over time
- Trees as hard collision stops
- Punishing player mistakes
- Monolithic code structure
- Sparse coin placement

## License

This is a personal project. Feel free to learn from the code and techniques, but please create your own original game rather than direct clones.

## Credits

Built with Three.js r128  
Inspired by SkiFree and modern skiing games  
Design philosophy: Flow over realism  

## Contact

For questions or collaboration, please open an issue on the repository.

---

**Remember:** If it feels right, it IS right. Flow beats correctness.
