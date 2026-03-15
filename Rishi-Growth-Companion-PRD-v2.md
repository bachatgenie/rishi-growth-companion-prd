# Product Requirements Document (PRD)
# Rishi's Growth Companion v2.0

---

## 1. Executive Summary

**Product Name:** Rishi's Growth Companion  
**Version:** 2.0  
**Target User:** Children (age 6-12) with parent oversight  
**Platform:** Web (HTML5/CSS/JS) - Single Page Application  
**Deployment:** Static hosting (GitHub Pages compatible)  

**Core Value Proposition:** A gamified task management system that motivates children to complete daily responsibilities through an ELO-based ranking system, earned game time, and built-in retro gaming (Road Fighter, 2048) with emulator support.

---

## 2. Feature Overview

### 2.1 Existing Features (to maintain)
- Task management with points/rewards
- ELO ranking system (400-3000 scale)
- Game time tracking (15 min daily limit)
- Parent dashboard (hidden access)
- Dual authentication (Child PIN + Parent password)
- Good/Bad behavior tracking
- LocalStorage persistence

### 2.2 New Features (v2.0)
1. **Built-in NES/Retro Emulator** - Play classic games
2. **2048 Puzzle Game** - Strategic number merging game
3. **Enhanced Road Fighter** - Improved racing experience
4. **Game Library** - Central hub for all games
5. **Emulator ROM management** - Upload and play ROMs

---

## 3. Detailed Requirements

### 3.1 Authentication System

#### Child Login
- **PIN:** 4-digit numeric (default: 1234)
- **UI:** Large touch-friendly number pad
- **Visual:** Animated mascot character reacting to input
- **Error handling:** 3 attempts before 1-minute lockout

#### Parent Login
- **Password:** Alphanumeric (default: bachatgenie2024)
- **Access URL:** `/parent.html` (separate page)
- **Hidden from child UI** - no visible link on main screen

### 3.2 Main Dashboard (Child View)

**Header Section:**
- Welcome message: "Welcome to Your World, Rishi!" (configurable name)
- Current ELO rank icon and score
- Today's earned game time (countdown timer)
- Settings gear (parent-only, requires PIN)

**Task Section:**
- Three default tasks:
  1. Outdoor Play (30 min) → +50 points, +5 min game time
  2. Chess Practice (20 min) → +40 points, +4 min game time
  3. Homework (45 min) → +60 points, +6 min game time
- Task cards with:
  - Marathi + English title
  - Duration badge
  - Points preview
  - "Start Task" / "Complete" buttons
  - Progress indicator when active

**Behavior Tracking:**
- Good behavior button (+10 points)
- Bad behavior button (-10 points)
- History log with timestamps

**Rank Display:**
- Current rank title (Beginner → Grandmaster)
- Progress bar to next rank
- ELO score prominently displayed
- Rank-up celebration animation

**Game Access:**
- "Play Games" button (enabled only if game time > 0)
- Locked state when no time available
- Visual indicator of remaining time

### 3.3 ELO Ranking System

**Ranks Configuration:**
```javascript
const RANKS = [
  { name: "Beginner", min: 400, max: 599, icon: "🌱" },
  { name: "Novice", min: 600, max: 799, icon: "🌿" },
  { name: "Learner", min: 800, max: 999, icon: "🍀" },
  { name: "Student", min: 1000, max: 1199, icon: "📚" },
  { name: "Practitioner", min: 1200, max: 1399, icon: "✏️" },
  { name: "Achiever", min: 1400, max: 1599, icon: "⭐" },
  { name: "Champion", min: 1600, max: 1799, icon: "🏆" },
  { name: "Expert", min: 1800, max: 1999, icon: "🎯" },
  { name: "Master", min: 2000, max: 2199, icon: "👑" },
  { name: "Grandmaster", min: 2200, max: 3000, icon: "🎖️" }
];
```

**ELO Calculation:**
- Base: 400
- Task completion: +points based on difficulty
- Good behavior: +10
- Bad behavior: -10
- Rank up trigger: Confetti animation + sound

### 3.4 Game Time System

**Daily Limit:** 15 minutes maximum

**Earning Game Time:**
- Completing tasks adds time to "bank"
- Bank accumulates but cannot exceed daily cap

**Consuming Game Time:**
- Each second of gameplay deducts from bank
- Real-time countdown HUD in games
- Warning at 2 minutes remaining
- Auto-pause at 0 minutes

**Parent Override:**
- Function: `resetGameTimeUsed()`
- Adds bonus time (parent-defined)
- Immediate effect without page refresh

**Data Structure:**
```javascript
{
  gameTimeEarned: number,      // Total earned today
  gameTimeUsed: number,        // Total used today
  lastPlayedDate: "YYYY-MM-DD", // For daily reset
  lastResetDate: "YYYY-MM-DD"   // Parent override tracking
}
```

### 3.5 Game Library

**Central Hub Page:** `games.html`

**Game Cards Grid:**
1. **Road Fighter** - Racing game (existing, enhanced)
2. **2048** - Puzzle game (new)
3. **Retro Emulator** - NES/SNES emulator (new)

**Card Design:**
- Game thumbnail/icon
- Title (Marathi + English)
- "Play" button (disabled if no time)
- High score display
- Time played today

### 3.6 Road Fighter Game (Enhanced)

**Core Mechanics:**
- Canvas-based racing game
- Player car at bottom, enemies from top
- Lane-based movement (3 lanes)
- Speed increases over time

**Controls:**
- Desktop: Arrow keys (left/right)
- Mobile: Touch left/right sides or swipe
- Touch-friendly hit areas

**UI Elements:**
- Score counter (top-left)
- Game time remaining (top-right, countdown)
- Speed indicator
- Pause button

**Game Over Conditions:**
- Crash with enemy car
- Time runs out (auto-pause)

**Enhancements from v1.0:**
- Particle effects on crash
- Smooth lane transition animation
- Difficulty scaling (speed increases every 1000 points)
- Power-ups (shield, slow motion)
- Sound effects (optional, muted by default)

### 3.7 2048 Game (New)

**Core Mechanics:**
- 4x4 grid
- Number tiles (powers of 2: 2, 4, 8, 16... 2048)
- Merge identical tiles by sliding
- New tile (2 or 4) spawns after each move
- Win condition: Create 2048 tile

**Controls:**
- Desktop: Arrow keys
- Mobile: Swipe (up/down/left/right)
- On-screen buttons for mobile (optional)

**UI Elements:**
- Current score (sum of merged tiles)
- Best score (persisted in localStorage)
- Game time remaining (countdown)
- New game button
- Undo button (optional, max 3 per game)

**Scoring:**
- Merging two tiles: Add tile value to score
- Creating 2048: +500 bonus points

**Game Over:**
- Grid full + no valid moves
- Option to continue playing ("Keep Going" mode)

**Visual Design:**
- Color-coded tiles (2=light, 2048=dark/contrast)
- Smooth slide animation (200ms)
- Merge pop animation
- Game over overlay

### 3.8 Retro Emulator (New)

**Framework:** Use existing JavaScript NES emulator (e.g., jsNES or similar MIT-licensed library)

**Features:**
- NES ROM support (.nes files)
- Save states (3 slots)
- Controller mapping
- Fullscreen mode
- Pause/Resume

**ROM Management:**
- Pre-loaded games (open source/homebrew only):
  - Super Mario Bros (if license allows, otherwise use homebrew)
  - Tetris clone
  - Pac-Man clone
- Upload custom ROMs (parent permission required)

**Controls:**
- Default: Arrow keys + Z (A) + X (B) + Enter (Start) + Shift (Select)
- Remappable
- Touch overlay for mobile (virtual D-pad + buttons)

**Game Time Integration:**
- Emulator runs within game time limit
- Pause when time expires
- Save state automatically on pause

**UI Elements:**
- ROM selection dropdown
- Save/Load state buttons
- Settings (controls, video, audio)
- Game time indicator

**Technical Requirements:**
- Include emulator library (CDN or bundled)
- File input for ROM upload
- localStorage for save states (base64 encoded)
- Canvas rendering

### 3.9 Parent Dashboard

**Access:** Separate page at `/parent.html`

**Authentication:** Parent password required

**Sections:**

1. **Child Statistics:**
   - Total ELO score
   - Current rank
   - Tasks completed this week
   - Behavior log (good/bad with timestamps)

2. **Game Time Management:**
   - Time used today / total earned
   - Reset button (add bonus time)
   - Override daily limit toggle
   - Game history (what was played, for how long)

3. **Task Management:**
   - Add/edit/delete tasks
   - Modify point values
   - Set custom durations
   - Mark tasks as complete/incomplete

4. **Settings:**
   - Change child name
   - Change PIN
   - Change parent password
   - Daily game time limit (default: 15 min)
   - Export/Import all data (JSON)

5. **Emulator Settings:**
   - Allowed ROMs list
   - Upload new ROMs (with license verification reminder)
   - Delete ROMs

**UI Design:**
- Professional dashboard layout
- Charts for progress (simple bar/line charts)
- Data tables with sorting
- Confirmation dialogs for destructive actions

---

## 4. Technical Architecture

### 4.1 File Structure
```
/root/
├── index.html              # Child login + main app
├── games.html              # Game library hub
├── parent.html             # Parent dashboard
├── road-fighter.html       # Road Fighter game
├── 2048.html               # 2048 game
├── emulator.html           # Retro emulator
├── css/
│   ├── main.css           # Shared styles
│   ├── games.css          # Game-specific styles
│   └── parent.css         # Dashboard styles
├── js/
│   ├── app.js             # Main app logic
│   ├── auth.js            # Authentication
│   ├── tasks.js           # Task management
│   ├── elo.js             # ELO system
│   ├── gametime.js        # Game time tracking
│   ├── games/
│   │   ├── road-fighter.js
│   │   ├── 2048.js
│   │   └── emulator.js
│   └── parent/
│       └── dashboard.js
└── assets/
    ├── images/
    ├── sounds/
    └── fonts/
```

### 4.2 Data Models

**User Data:**
```javascript
{
  childName: "Rishi",
  childPIN: "1234",
  parentPassword: "bachatgenie2024",
  currentELO: 400,
  rank: "Beginner",
  createdAt: "ISO_DATE"
}
```

**Tasks:**
```javascript
[
  {
    id: "task_1",
    titleEN: "Outdoor Play",
    titleMR: "बाहेर खेळ",
    duration: 30,
    points: 50,
    gameTimeReward: 5,
    completed: false,
    completedAt: null,
    createdAt: "ISO_DATE"
  }
]
```

**Game Time:**
```javascript
{
  earned: 0,           // minutes
  used: 0,             // minutes
  lastResetDate: "YYYY-MM-DD",
  dailyLimit: 15       // minutes
}
```

**Behavior Log:**
```javascript
[
  {
    type: "good" | "bad",
    points: 10 | -10,
    note: "optional note",
    timestamp: "ISO_DATE"
  }
]
```

**Game Scores:**
```javascript
{
  roadFighter: {
    highScore: 0,
    gamesPlayed: 0,
    totalTime: 0
  },
  "2048": {
    highScore: 0,
    bestTile: 0,
    gamesPlayed: 0,
    totalTime: 0
  },
  emulator: {
    recentROMs: [],
    saveStates: {}
  }
}
```

### 4.3 localStorage Schema

**Keys:**
- `rgc_user` - User profile and auth
- `rgc_tasks` - Task list
- `rgc_elo` - ELO score and history
- `rgc_gametime` - Game time tracking
- `rgc_behavior` - Behavior log
- `rgc_scores` - High scores
- `rgc_settings` - App settings
- `rgc_roms` - Emulator ROM list (base64 or references)
- `rgc_savestates` - Emulator save states

### 4.4 Browser Compatibility

**Target:**
- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (iOS 14+, macOS 11+)
- Mobile Chrome/Safari

**Requirements:**
- localStorage support
- Canvas API
- ES6+ JavaScript
- Touch events (for mobile)

---

## 5. UI/UX Specifications

### 5.1 Design System

**Colors:**
- Primary: #667eea (purple-blue)
- Secondary: #764ba2 (purple)
- Accent: #ffd700 (gold)
- Success: #4ecdc4 (teal)
- Warning: #ff6b6b (coral)
- Background: #f8f9fa (light gray)
- Card: #ffffff (white)
- Text: #333333 (dark gray)

**Typography:**
- Headings: 'Segoe UI', sans-serif, bold
- Body: 'Segoe UI', sans-serif, regular
- Marathi text: 'Noto Sans Devanagari', sans-serif

**Spacing:**
- Base unit: 8px
- Card padding: 24px
- Section gap: 32px
- Border radius: 12px (cards), 8px (buttons)

### 5.2 Animations

**Timing:**
- Quick feedback: 150ms
- Standard transitions: 300ms
- Page transitions: 400ms
- Celebrations: 1000ms

**Easing:**
- Standard: ease-out
- Bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55)

**Effects:**
- Rank up: Confetti + scale pulse
- Task complete: Checkmark draw + points float up
- Game over: Shake + fade
- Button press: Scale 0.95

### 5.3 Responsive Breakpoints

- Mobile: < 576px
- Tablet: 576px - 992px
- Desktop: > 992px

**Mobile Optimizations:**
- Touch targets minimum 44x44px
- Bottom navigation bar
- Swipe gestures for games
- Simplified parent dashboard

---

## 6. Game Specifications

### 6.1 Road Fighter

**Canvas:** 400x600 (mobile), 600x800 (desktop)

**Entities:**
- Player car: 50x80px, bottom center
- Enemy cars: 50x80px, various speeds
- Road: 3 lanes, scrolling background
- Particles: 4x4px, on crash

**Gameplay:**
- Spawn rate: Every 1-2 seconds (random)
- Speed increase: +10% every 1000 points
- Max speed: 3x base

**Code Structure:**
```javascript
class RoadFighter {
  constructor(canvas)
  init()
  spawnEnemy()
  update()
  render()
  handleInput()
  checkCollision()
  gameOver()
  pause()
}
```

### 6.2 2048

**Grid:** 4x4, tile size 80px (mobile), 100px (desktop)

**Tile Colors:**
- 2: #eee4da
- 4: #ede0c8
- 8: #f2b179
- 16: #f59563
- 32: #f67c5f
- 64: #f65e3b
- 128: #edcf72
- 256: #edcc61
- 512: #edc850
- 1024: #edc53f
- 2048: #edc22e

**Animations:**
- Slide: 200ms, ease-out
- Pop (new tile): scale 0 to 1, 200ms
- Merge pulse: scale 1 to 1.2 to 1, 100ms

**Code Structure:**
```javascript
class Game2048 {
  constructor(gridElement)
  setupInput()
  addRandomTile()
  move(direction)
  mergeTiles()
  checkWin()
  checkGameOver()
  render()
}
```

### 6.3 Emulator

**Libraries:**
- jsNES (https://github.com/bfirsh/jsnes) - MIT License
- OR nesemujs (alternative)

**Features:**
- ROM loading (FileReader API)
- Save states (JSON serialization)
- Controller mapping
- Audio (Web Audio API)

**UI Layout:**
- Top: ROM selector, Save/Load buttons
- Center: Canvas (256x240, scaled)
- Bottom: Virtual controls (mobile), Settings

---

## 7. Implementation Checklist

### Phase 1: Core (Days 1-2)
- [ ] Setup file structure
- [ ] Authentication system
- [ ] Main dashboard UI
- [ ] Task management
- [ ] ELO system
- [ ] Game time tracking
- [ ] localStorage persistence

### Phase 2: Games (Days 3-4)
- [ ] Game library hub page
- [ ] Road Fighter (enhanced)
- [ ] 2048 game
- [ ] Game time integration in all games
- [ ] High score persistence

### Phase 3: Emulator (Days 4-5)
- [ ] Integrate jsNES library
- [ ] ROM upload system
- [ ] Save/load states
- [ ] Controller mapping
- [ ] Mobile touch controls

### Phase 4: Parent Dashboard (Days 5-6)
- [ ] Authentication
- [ ] Statistics view
- [ ] Task management
- [ ] Game time controls
- [ ] Data export/import
- [ ] Emulator management

### Phase 5: Polish (Days 6-7)
- [ ] Animations and effects
- [ ] Responsive design
- [ ] Sound effects
- [ ] Testing and bug fixes
- [ ] Documentation

---

## 8. Sample Code Snippets

### 8.1 Game Time Manager
```javascript
class GameTimeManager {
  constructor() {
    this.data = this.load();
    this.checkDailyReset();
  }

  load() {
    const saved = localStorage.getItem('rgc_gametime');
    return saved ? JSON.parse(saved) : {
      earned: 0,
      used: 0,
      lastResetDate: new Date().toDateString(),
      dailyLimit: 15
    };
  }

  save() {
    localStorage.setItem('rgc_gametime', JSON.stringify(this.data));
  }

  checkDailyReset() {
    const today = new Date().toDateString();
    if (this.data.lastResetDate !== today) {
      this.data.earned = 0;
      this.data.used = 0;
      this.data.lastResetDate = today;
      this.save();
    }
  }

  earn(minutes) {
    this.data.earned = Math.min(
      this.data.earned + minutes,
      this.data.dailyLimit
    );
    this.save();
  }

  use(seconds) {
    const minutes = seconds / 60;
    this.data.used += minutes;
    this.save();
  }

  getRemaining() {
    return Math.max(0, this.data.earned - this.data.used);
  }

  hasTime() {
    return this.getRemaining() > 0;
  }

  formatTime(minutes) {
    const mins = Math.floor(minutes);
    const secs = Math.floor((minutes - mins) * 60);
    return `${mins}:${secs.toString().padStart(2, '0')}`;
  }
}
```

### 8.2 ELO System
```javascript
class ELOSystem {
  constructor() {
    this.score = this.load();
    this.ranks = [
      { name: "Beginner", min: 400, max: 599, icon: "🌱" },
      { name: "Novice", min: 600, max: 799, icon: "🌿" },
      { name: "Learner", min: 800, max: 999, icon: "🍀" },
      { name: "Student", min: 1000, max: 1199, icon: "📚" },
      { name: "Practitioner", min: 1200, max: 1399, icon: "✏️" },
      { name: "Achiever", min: 1400, max: 1599, icon: "⭐" },
      { name: "Champion", min: 1600, max: 1799, icon: "🏆" },
      { name: "Expert", min: 1800, max: 1999, icon: "🎯" },
      { name: "Master", min: 2000, max: 2199, icon: "👑" },
      { name: "Grandmaster", min: 2200, max: 3000, icon: "🎖️" }
    ];
  }

  load() {
    return parseInt(localStorage.getItem('rgc_elo')) || 400;
  }

  save() {
    localStorage.setItem('rgc_elo', this.score);
  }

  addPoints(points) {
    const oldRank = this.getCurrentRank();
    this.score = Math.max(400, Math.min(3000, this.score + points));
    this.save();
    const newRank = this.getCurrentRank();
    
    if (newRank.name !== oldRank.name && points > 0) {
      this.onRankUp(newRank);
    }
  }

  getCurrentRank() {
    return this.ranks.find(r => this.score >= r.min && this.score <= r.max);
  }

  getProgress() {
    const rank = this.getCurrentRank();
    const range = rank.max - rank.min;
    const progress = this.score - rank.min;
    return (progress / range) * 100;
  }

  onRankUp(rank) {
    // Trigger confetti, sound, notification
    console.log(`Rank up! Now ${rank.name} ${rank.icon}`);
  }
}
```

---

## 9. Security Considerations

- All data stored client-side (localStorage)
- No sensitive data transmitted over network
- Parent password should be hashed (at minimum base64, ideally bcrypt)
- Emulator ROMs: Only use legally owned/homebrew ROMs
- Child PIN: Simple 4-digit acceptable for local use

---

## 10. Deployment Instructions

1. **GitHub Pages:**
   - Push to GitHub repository
   - Enable Pages in settings
   - Use main branch /docs or root

2. **Netlify:**
   - Connect GitHub repo
   - Auto-deploy on push
   - Custom domain optional

3. **Local Development:**
   - Any static file server
   - `python -m http.server 8000`
   - `npx serve .`

---

## 11. Success Metrics

- Child completes 3+ tasks daily
- Game time earned = time spent playing (balanced)
- ELO score increases steadily
- Parent dashboard actively used
- No lost data (reliable localStorage)

---

**END OF PRD**

**Notes for Developer:**
- Keep code modular and well-commented
- Use vanilla JavaScript (no frameworks required)
- Prioritize mobile responsiveness
- Test thoroughly on target devices
- Include console logs for debugging (remove in production)
