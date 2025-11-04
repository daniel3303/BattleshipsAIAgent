# Battleships AI - JavaScript Artificial Intelligence

A web-based Battleships game featuring an intelligent AI opponent powered by a utility-based decision system with multiple heuristics.

## How to Run

1. **Start the web server:**
   ```bash
   python3 -m http.server 8000
   ```

2. **Open in browser:**
   ```
   http://localhost:8000
   ```

3. **Play the game:**
   - Select ships from the left panel
   - Click "Rodar Navio" to rotate ship orientation
   - Place all your ships on your board (left side)
   - Click on the computer's board (right side) to shoot

## Implementation Details

### AI Architecture

The AI uses a **utility-based decision system** that evaluates each cell on the grid using multiple weighted heuristics to determine the optimal shot.

#### Core Components

**UtilityGrid** (`js/agents/UtilityGrid.js`)
- Maintains a 10x10 grid of UtilityCell objects
- Combines multiple heuristics to calculate utility values for each cell
- Returns the best position(s) to shoot based on maximum utility
- Dynamically updates after each shot

**AIPlayer** (`js/agents/AIPlayer.js`)
- Manages the AI's game state and decision-making
- Tracks alive boats: [2, 3, 3, 4, 5] length ships
- Uses UtilityGrid to select optimal targets
- Updates grid state based on hits, misses, and sunk boats

**UtilityCell** (`js/agents/UtilityCell.js`)
- Represents a single grid cell with utility value and state
- States: EMPTY, HIT, MISSED, BOAT_SUNK

### Three-Heuristic Strategy

The AI combines three weighted heuristics to make intelligent decisions:

#### 1. FirstHeuristic (Weight: 1)
**Base Utility Heuristic**
- Assigns basic utility to all unshot cells
- Provides baseline value for exploration
- Ensures all valid cells have minimum consideration

#### 2. SecondHeuristic (Weight: 10)
**Probability Density Heuristic**
- Calculates how many different boat configurations can fit through each cell
- Scans in all four directions (left, right, up, down) to count empty adjacent cells
- For each alive boat, computes the number of valid placements that include the target cell
- Prioritizes cells where more boats could potentially be located
- Adapts dynamically as boats are sunk (removed from aliveBoats array)

#### 3. ThirdHeuristic (Weight: 500)
**Hunt Mode Heuristic**
- Heavily prioritizes cells adjacent to confirmed hits
- Searches in line with HIT cells to finish sinking damaged boats
- Adds 0.5 score per adjacent HIT cell in all four directions
- With weight 500, this dominates decision-making when boats are partially hit
- Ensures AI focuses on destroying damaged ships before seeking new targets

### Game Flow

**Board System** (`js/board/`)
- `Board.js` - Core board logic and tile management
- `BoardFacade.js` - Simplified interface for game operations
- `PlayerBoardFacade.js` - Human player board management
- `AIBoardFacade.js` - AI player board with automatic boat placement
- `Tile.js` - Individual cell state and boat tracking

**Game Controller** (`js/BattleShips.js`)
- Manages game lifecycle and win/loss conditions
- Coordinates player and computer boards
- Handles turn management and game state

### Technology Stack

- Pure JavaScript (ES6 classes)
- Bootstrap 4 for UI
- jQuery for DOM manipulation
- Object-oriented architecture with inheritance

## Resources

Article: https://www.cybtricks.com/inteligencia-artificial-javascript-vence-humanos-batalha-naval/
Demo: http://cybtricks.com/dev/battleships-ai/
