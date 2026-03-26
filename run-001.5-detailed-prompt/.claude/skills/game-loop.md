# Browser Game Loop Implementation

## Overview
This skill describes best practices for implementing a performant and maintainable game loop in browser-based games. These patterns ensure smooth animation, consistent timing, and separation of concerns.

## Core Principles

### 1. Use requestAnimationFrame
Always use `requestAnimationFrame` (RAF) instead of `setInterval` or `setTimeout` for the game loop:
- RAF synchronizes with browser refresh rate (typically 60fps)
- Automatically pauses when tab is not visible (saves CPU/battery)
- Provides high-resolution timestamps for accurate timing
- Prevents screen tearing and stuttering

```javascript
function gameLoop(timestamp) {
  // Game logic here
  requestAnimationFrame(gameLoop);
}
requestAnimationFrame(gameLoop);
```

### 2. Separate update() and render()
Maintain clear separation between game logic and rendering:

```javascript
function update(deltaTime) {
  // Game logic: physics, collisions, AI, input handling
  // Update game state variables
  player.update(deltaTime);
  enemies.forEach(e => e.update(deltaTime));
  checkCollisions();
}

function render() {
  // Drawing only: clear canvas, draw sprites, UI
  // No game state changes here
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  player.draw(ctx);
  enemies.forEach(e => e.draw(ctx));
}

function gameLoop(timestamp) {
  const deltaTime = (timestamp - lastTime) / 1000;
  lastTime = timestamp;
  
  update(deltaTime);
  render();
  
  requestAnimationFrame(gameLoop);
}
```

Benefits:
- Easier to debug and test
- Can run physics at different rate than rendering
- Clear responsibilities for each function
- Simpler to add features like slow-motion or pause

### 3. Use Delta Timing
Always use delta time (elapsed time since last frame) to ensure consistent behavior across different frame rates:

```javascript
let lastTime = 0;

function gameLoop(timestamp) {
  // Calculate delta in seconds
  const deltaTime = (timestamp - lastTime) / 1000;
  lastTime = timestamp;
  
  // Use delta for frame-independent movement
  player.x += player.velocity * deltaTime;
  
  update(deltaTime);
  render();
  
  requestAnimationFrame(gameLoop);
}
```

Why delta timing matters:
- Game runs at same speed on 60fps, 120fps, or 30fps displays
- Handles frame drops gracefully
- Makes physics calculations framerate-independent
- Use format: `newValue = oldValue + (rate * deltaTime)`

### 4. Avoid React State for Core Game Loop
Do NOT use React state (useState, setState) for rapidly changing game state:

**BAD:**
```javascript
const [playerX, setPlayerX] = useState(0);
const [playerY, setPlayerY] = useState(0);
const [enemies, setEnemies] = useState([]);

// This causes re-renders every frame! (60fps = 60 re-renders/sec)
function gameLoop() {
  setPlayerX(x => x + velocity);  // Triggers re-render
  setEnemies(e => updateEnemies(e));  // Triggers re-render
}
```

**GOOD:**
```javascript
// Keep game state in plain objects/refs
const gameState = useRef({
  player: { x: 0, y: 0, velocity: 5 },
  enemies: [],
  score: 0
}).current;

// Update directly without triggering re-renders
function update(deltaTime) {
  gameState.player.x += gameState.player.velocity * deltaTime;
  updateEnemies(gameState.enemies, deltaTime);
}

// Use React state only for UI elements that don't update every frame
const [isPaused, setIsPaused] = useState(false);
const [finalScore, setFinalScore] = useState(0);
```

Use React state for:
- Game over screens
- Pause state
- Menu navigation
- Final scores/stats
- Settings changes

Use refs/plain objects for:
- Player position, velocity
- Enemy positions and states
- Projectiles, particles
- Current score (update UI periodically, not every frame)
- Anything that changes every frame

### 5. Canvas Reference Pattern
When using HTML5 Canvas with React:

```javascript
function Game() {
  const canvasRef = useRef(null);
  const gameState = useRef({ /* game state */ }).current;
  
  useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    let animationId;
    let lastTime = 0;
    
    function gameLoop(timestamp) {
      const deltaTime = (timestamp - lastTime) / 1000;
      lastTime = timestamp;
      
      update(gameState, deltaTime);
      render(ctx, gameState);
      
      animationId = requestAnimationFrame(gameLoop);
    }
    
    animationId = requestAnimationFrame(gameLoop);
    
    // Cleanup on unmount
    return () => cancelAnimationFrame(animationId);
  }, []); // Empty deps - loop runs independently
  
  return <canvas ref={canvasRef} width={800} height={600} />;
}
```

### 6. Additional Best Practices

**Fixed Timestep for Physics (Advanced):**
For precise physics, consider a fixed timestep accumulator:

```javascript
const FIXED_TIMESTEP = 1/60; // 60 updates per second
let accumulator = 0;

function gameLoop(timestamp) {
  const deltaTime = Math.min((timestamp - lastTime) / 1000, 0.1);
  lastTime = timestamp;
  accumulator += deltaTime;
  
  // Update at fixed intervals
  while (accumulator >= FIXED_TIMESTEP) {
    update(FIXED_TIMESTEP);
    accumulator -= FIXED_TIMESTEP;
  }
  
  render();
  requestAnimationFrame(gameLoop);
}
```

**Performance Tips:**
- Avoid creating objects in the game loop (pre-allocate pools)
- Batch similar drawing operations
- Use integer positions when possible
- Profile regularly with browser DevTools
- Consider using OffscreenCanvas for complex rendering

**Input Handling:**
Track input state separately, poll in update():

```javascript
const keys = {};
window.addEventListener('keydown', e => keys[e.key] = true);
window.addEventListener('keyup', e => keys[e.key] = false);

function update(deltaTime) {
  if (keys['ArrowLeft']) player.x -= speed * deltaTime;
  if (keys['ArrowRight']) player.x += speed * deltaTime;
}
```

## Summary
1. Use `requestAnimationFrame` for the loop
2. Separate `update(deltaTime)` and `render()`
3. Use delta timing for frame-independent behavior
4. Keep game state in refs, not React state
5. Only trigger React re-renders for UI updates, not game state
