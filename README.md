# Minesweeper AI

A Python implementation of the classic Minesweeper game with an intelligent AI player that uses logical reasoning to solve the puzzle.

## Overview

This project implements a Minesweeper game with a sophisticated AI agent that uses knowledge-based reasoning to make optimal moves. The AI builds a knowledge base of logical sentences about the game state and uses inference rules to determine safe moves and mine locations.

## Features

- **Interactive Minesweeper Game**: Play the classic Minesweeper game with a graphical interface
- **AI Player**: Watch an AI agent solve Minesweeper using logical reasoning
- **Knowledge-Based AI**: The AI uses propositional logic and inference to make intelligent decisions
- **Visual Interface**: Clean, modern GUI built with Pygame
- **Customizable Game Settings**: Adjustable board size and mine count

## How It Works

### Game Logic (`minesweeper.py`)

The project consists of three main classes:

1. **Minesweeper**: Core game logic and board representation
2. **Sentence**: Represents logical statements about cell states
3. **MinesweeperAI**: Intelligent agent that uses logical reasoning

### AI Strategy

The AI uses a knowledge-based approach:

1. **Knowledge Base**: Maintains a list of logical sentences about cell states
2. **Safe Move Detection**: Identifies cells that are guaranteed to be safe
3. **Mine Detection**: Identifies cells that are guaranteed to contain mines
4. **Inference**: Uses logical inference to derive new knowledge from existing information
5. **Random Moves**: Falls back to random moves when no safe moves are available

### Key AI Methods

- `add_knowledge()`: Processes revealed cells and updates the knowledge base
- `make_safe_move()`: Returns a guaranteed safe move if available
- `make_random_move()`: Makes a random move when no safe moves are known
- `mark_mine()` / `mark_safe()`: Updates knowledge when cells are determined to be mines or safe

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/minesweeper.git
cd minesweeper
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the game:
```bash
python runner.py
```

### Game Controls

- **Left Click**: Reveal a cell
- **Right Click**: Flag/unflag a cell as a mine
- **AI Move Button**: Let the AI make a move
- **Reset Button**: Start a new game

### Game Rules

- Click on cells to reveal them
- Numbers show how many mines are adjacent to that cell
- Right-click to flag cells you think contain mines
- Win by flagging all mines correctly
- Lose if you click on a mine

## Project Structure

```
minesweeper/
├── assets/
│   ├── fonts/
│   │   └── OpenSans-Regular.ttf
│   └── images/
│       ├── flag.png
│       └── mine.png
├── minesweeper.py          # Core game logic and AI
├── runner.py              # GUI and game runner
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## Technical Details

### AI Algorithm

The AI implements a constraint satisfaction approach:

1. **Initial Knowledge**: When a cell is revealed, create a sentence about its neighbors
2. **Deduction**: Apply logical rules to determine safe cells and mines
3. **Inference**: Use subset elimination to derive new knowledge
4. **Decision Making**: Prioritize safe moves over random moves

### Logical Reasoning

The AI uses two main inference rules:

- **Known Safes**: If count = 0, all cells in the sentence are safe
- **Known Mines**: If count = number of cells, all cells are mines
- **Subset Elimination**: If sentence A is a subset of sentence B, create a new sentence B - A

## Requirements

- Python 3.6+
- Pygame 2.0+

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Based on the CS50 AI course Minesweeper project
- Uses Pygame for the graphical interface
- Font: Open Sans (SIL Open Font License)

## Future Enhancements

- [ ] Difficulty levels (Easy, Medium, Hard)
- [ ] Statistics tracking
- [ ] Custom board sizes
- [ ] Sound effects
- [ ] Improved AI algorithms
- [ ] Multiplayer mode