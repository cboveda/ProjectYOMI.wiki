# Gameplay Loop

- The gameplay loop consists the following core elements:
    - Turn
        - A turn is an instance of simultaneous move selection by both players in secret, and the execution of their selected moves. 
        - Players have a limited amount of time to select their move for each turn.
        - Player values like health, special meter, combo counter, and positioning will be updated based on the results of the turn.
    - Round
        - A round consists of a series of turns.
        - A round ends when one player's health is depleted or they are knocked out of the ring. 
    - Match 
        - A match consists of a series of rounds in a best of *X* format. 
        - Thus by winning enough turns a player can win a round, and by winning enough rounds they can win a match.

# Strategy

- Yomi as defined by the Fighting Game Glossary means:


# Moves

## Core

- There are four core moves that all characters have access to:
    - Light Attack
    - Heavy Attack
    - Parry
    - Grab
- Each of the moves defeats a subset of other core moves.
    - Ex: Light attack defeats heavy attack and grab
- Not all of the moves are equal. Some moves defeat two others, and some defeat only one other.
- The imbalance of the interaction graph is intended to create motivation in move selection.
    - Light attack and heavy attack are both (+2/-1) in the interaction graph, making them favorable moves.
    - The favorability of light and heavy makes their respective counters *more* favorable.
    - Knowing that their opponent may choose a counter to the favorable moves, a player may select a less favorable move intentionally.
    - *I know that you know that I know that...*


[[/images/CoreMoveInteractions-2.png|Diagram showing the interactions between all of the core moves]]

## Special

### Interactions

- All characters have access to a fifth move: their special.
- A special move is not available by default--it is only usable when a player has filled their special meter.
- The special move balances the move diagram by defeating the light and heavy attacks, while losing to the parry and grab.
    - In other words, while a player has a special available, all moves have (+2/-2) in the interaction graph.
- Balancing the move diagram removes the motivation that the imbalance created, but replaces it with new motivation: will my opponent spend their special, or hold it?
    - Example scenario: Player A has a special available.
    - Player B knows that Parry and Grab defeat the special and chooses one of these options
    - Player A knows that Player B may counter the special, so they may select Heavy to counter the counters.
    - Player B knows that Player B may play Heavy to counter the counters, so they select Light Attack.
    - Player A selects the Special to read the Light attack from Player B.

[[/images/SpecialMoveInteractions.png|Diagram showing the interactions between moves when specials are active]]

### Effects

- Each character's special effect will also have a unique effect upon activation. 
- Whether the execution of the effect depends on the result of that turn (i.e. if the special "hit") will vary between the special move implementations for each character.
    - Ex: one character's special might apply a debuff to the opponent only if it hits, while another characters special might give themself a buff regardless if it hit.

# Characters