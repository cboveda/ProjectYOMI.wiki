# Combat Flow

- Turn
    - A turn is an instance of simultaneous move selection by both players in secret, and the execution of the selected moves. 
    - Players have a limited amount of time to select their move for each turn.
- Round
    - A round consists of a series of turns.
    - A round ends when one player's health is depleted or they are knocked out of the ring. 
- Game 
    - A game consists of a series of rounds in a best of *X* format. 

Thus by winning enough turns a player can win a round, and by winning enough rounds they can win a game.

# Moves

## Core

- There are four core moves that all characters have access to. 
- Each of the moves defeats a subset of other core moves.
    - *Ex: Light attack defeats heavy attack and grab*
- Not all of the moves are equal. Some moves defeat two others, and some defeat only one other.
- The imbalance of the interaction graph is intended to create motivation in move selection.
    - Light attack and heavy attack are both (+2:-1) in the interaction graph, making them favorable moves.
    - The favorability of light and heavy makes their respective counters *more* favorable.
    - Knowing that their opponent may choose a counter to the favorable moves, a player may select a less favorable move intentionally.
    - *I know that you know that I know that...*


![Diagram showing the interactions between all of the core moves](/images/CoreMoveInteractions-2.png)

## Special

- All characters have access to a fifth move: their special.
- A special move is not available by default--it is only usable when a player has filled their special meter.
- The special move balances the inherently imbalanced core move diagram by defeating the light and heavy attacks, while losing to the parry and grab (making all moves have 2 advantages and 2 disadvantages in the graph)