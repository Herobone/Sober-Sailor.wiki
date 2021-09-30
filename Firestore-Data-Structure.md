# Firestore Data Structure
```bash=
Firestore Root
├── games
	├── {gameID}
	│	├── players
	│	│	└── {uid}
	│	│	      ├── answer
	│	│	      ├── nickname
	│	│	      └── sips
	│	├── minigames
	│	│	└── tictactoe
	│	│		├── squares
	│	│		├── stepNumber
	│	│		├── isXNext
	│	│		├── playerX
	│	│		└── playerO
	│	├── currentTask
	│	├── type
	│	├── taskTarget
	│	├── penalty
	│	├── round
	│	├── host
	│	├── pollState
	│	├── evalState
	│	├── created
	│	├── register
	│	├── evaluationScoreboard
	│	└── scoreboard

```