# Firestore Data Structure
```bash=
Firestore Root
├── {gameID}
	├── general
	│	├── players
	│	│	└── {uid}
	│	│	      ├── answer
	│	│	      ├── nickname
	│	│	      └── sips
	│	├── created
	│	├── currentTask
	│	├── evalStata
	│	├── host
	│	├── penalty
	│	├── pollState
	│	├── round
	│	├── taskTarget
	│	└── type
	├── register
	│	└── playerUidMap
	├── tictactoe
	│	├── squares
	│	├── stepNumber
	│	├── isXNext
	│	├── playerX
	│	└── playerO
	└── diow
		├── word
		└── answers
```