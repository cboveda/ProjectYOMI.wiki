# Strategy

- The word ***Yomi*** means to read your opponent's intentions and counter them (Fighting Game Glossary [(:link:)](https://glossary.infil.net/?t=Yomi)).
- This game is fundamentally about observing your opponent, knowing their motivations and patterns, and selecting the correct move to counter them.
- Effectively countering your opponent will require game knowledge of move interactions, character effects, special moves, and combo paths, and the ability to apply that knowledge rapidly within the short turn duration.

---

# Gameplay Loop

- The gameplay loop consists of the following elements:
    - Turn
        - A turn is an instance of simultaneous move selection by both players in secret, and the execution of their selected moves. 
        - Players have a limited amount of time to select their move for each turn.
        - Player values like health, special meter, combo counter, and positioning will be updated based on the results of the turn.
    - Round
        - A round consists of a series of turns.
        - A round ends when one player's health is depleted or they are knocked out of the ring. 
    - Match 
        - A match consists of a series of rounds in a best of *X* format. 
- Thus, by winning enough turns a player can win a round, and by winning enough rounds they can win a match.        

---

# Moves

## Core

### Types
- There are four core move types that all characters have access to:
    - Light Attack
    - Heavy Attack
    - Parry
    - Grab

### Interactions

- Each of the moves defeats a subset of other core moves.
    - Ex: Light attack defeats heavy attack and grab.
- Not all of the moves are equal. Some moves defeat two others, and some defeat only one other.
- The imbalance of the interaction graph is intended to create motivation in move selection.
    - Light attack and heavy attack are both (+2/-1) in the interaction graph, making them favorable moves.
    - The favorability of light and heavy makes their respective counters *more* favorable.
    - Knowing that their opponent may choose a counter to the favorable moves, a player may select a less favorable move intentionally.
    - *I know that you know that I know that...*
- Clashes, or situations where both characters selected the same move, will do chip damage to both players to prevent rounds from getting stalled and taking too long.

    [[/images/CoreMoveInteractions.png|Diagram showing the interactions between all of the core moves]]

## Special Moves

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

- Each character's special move will also have a unique effect upon activation. 
- Whether the execution of the effect depends on the result of that turn (i.e. if the special "hit") will vary between the special move implementations for each character.
    - Ex: one character's special might apply a debuff to the opponent only if it hits, while another characters special might give themself a buff regardless if it hit.
- Ideas for special move effects:
    - Deal double knockback
    - Deal double damage if used with a combo count >2.
    - Lock out the opponents move from being selected again for X turns.
    - Reset player positions to the center of the stage.

---

# Combos

## General

- All characters will have combo sequences that will do extra damage if selected.
- Generally, parry is not a combo follow-up option (although it is a viable mix-up)
- Outside of a combo, the player must get an opening hit by landing any move which will then start a combo path.
- Combo path definitions for each character will have two parts: the follow-up move for a hit in a "fresh" combo, and the follow-up move for a hit in a "not fresh" combo.
- Combos do not naturally end. A player may continue down their combo path for as long as they choose to, however...
- Each character will have a single move that is emphasized in their combo paths
    - That move will only combo into itself in a combo sequence when it is not the opening move. 
    - This means that eventually the combo will get "stale" with repeat moves, unless:
        - they land a special move (refreshing the combo and keeping the damage amp), 
        - they successfully land a mix-up (refreshing the combo and keeping the damage amp), or 
        - they land a normal move (losing the damage amp and resetting their combo count).

## Mix-ups

- A mix-up is when a player selects an option that counters the counter to their combo path.
- Successfully landing a mix-up will count as continuing a combo
    - The combo count will increase
    - The move will benefit from being part of a combo
    - The combo path is "refreshed", such that the next follow-up is determined as if the mix-up was a new opener.
- The following diagram assumes mix-ups hit the combo counters (i.e. were not normal hits)

    [[/images/ComboPathsAndMix-ups.png|A diagram illustrating the decision making challenge introduced by the combo system]]

## Normal hits

- If a player achieves a hit after a combo opener, but the move was either: A) Not the next move in their combo path, B) A mix-up selection but the opponent did not choose the counter to their combo, or C) Neither their combo move nor a successful mix-up, then it is a normal hit
    - The combo count will **not** increase
    - The move will **not** benefit from being part of a combo for damage/special meter/knockback calculation
    - That hit will be considered an opener in the combo path

## Specials in Combos

- Specials may be used as part of a combo sequence or as part of an opener.
- Because combos do not affect the ability to use a special, specials are not included in the combo path tables in the [Characters](#Characters) section for clarity.
- If used as part of a combo sequence, they will receive the combo damage benefit.
- After using a special move, ANY move will count as continuing the combo sequence, similar to mix-ups:
    - The combo count will increase
    - The move will benefit from being part of a combo
    - The combo path is "reset", such that the next follow-up is determined as if the move was a new opener.

## Clashes in Combos

- When a clash occurs during a combo sequence, the combo state is returned to neutral, and neither player has an active combo sequence.
- Both players will take the standard amount of chip damage.
- Therefore, forcing a clash is a way to challenge a combo and break it.

## Strategy Impact

- The extra damage bonus from a combo move will be minor. 
    - Not so significant that risking the combo move is always the best choice, but 
    - Not so insignificant that it does not have an impact on the round 
    - Perhaps in the range of 25%-34% extra damage, so that hitting 3 or 4 combo empowered moves removes one total move required to reduce opponent health to 0. 
- The opponent's combo path will not be displayed to the player. 
    - This encourages players to learn the combos of other characters, to know what the follow ups are and how to counter them.
    - This decision to obscure that information will be evaluated during playtesting.
    - Perhaps the opponent combo path could be shown for "casual" format games, and hidden for "competetive" format games.
- Each turn, 
    - the player in a combo will have to decide between:
        - choosing the combo move for extra damage, 
        - attempting to counter the counter to their combo move with a mix-up, 
        - using their special if it is available, 
        - or dropping the combo and pick a normal move.
    - the opposing player will have to decide between:
        - countering the combo move, 
        - countering the mix-up, 
        - challenging the combo/mix-up with a clash, 
        - or going for a hard read on a normal move.

---

# Evaluating Combat

- Evaluation of each turn depends on a combination of the following:
    - Is the game in a neutral state, or did a player get a hit last turn?
    - If a player got a hit last turn, were they in a combo?
    - If a player is in a combo, did the last hit refresh their combo tree (i.e. a special or successful mix-up)?
    - If a player is in a combo, is their current move a continuation of the combo path, a mix-up option, or neither?
- The following diagram illustrates the 5 possible outcomes after a light attack combo opener (using the "Finesse" character tree).

    [[/images/CombatEvaluationExample.png|Visual representation of an example of combat evaluation]]

---

# Characters

- At launch, the game will feature three unique characters.
    - Each character has different combo paths and "focus move" of their combos
    - Each character has unique special move effects
- Until the charcters have names, they are being identified by the general attribute that they embody: strength, agility, and finesse.

## Strength Character

### Combo Paths

- Focus move: `Heavy`.
- Combo Table:

    <table>
        <tr>
            <th rowspan=2>Last Move</th>
            <th colspan=2 style="text-align: center">Next Move</th>
        </tr>
        <tr>
            <th>Was last move an opener, mix-up, or used after special?<br />(i.e. Fresh?)</th>
            <th>Else</th>
        </tr>
        <tr>
            <td><code>Light</code></td>
            <td><code>Heavy</code></td>
            <td><code>Heavy</code></td>
        </tr>
        <tr>
            <td><code>Heavy</code></td>
            <td><code>Grab</code></td>
            <td><code>Heavy</code></td>
        </tr>
        <tr>
            <td><code>Parry</code></td>
            <td><code>Heavy</code></td>
            <td><code>Light</code></td>
        </tr>
        <tr>
            <td><code>Grab</code></td>
            <td><code>Light</code></td>
            <td><code>Heavy</code></td>
        </tr>
    </table>

- Combo Diagram:

    [[/images/StrengthComboDiagram.png|Strength combo diagram]]

- Example sequences:

    *(MU) = Mix-up hit; (N) = Normal hit, combo dropped*
    
    - `Light` &rarr; `Heavy` &rarr; `Heavy`
    - `Light` &rarr; `Parry` (MU) &rarr; `Heavy`
    - `Light` &rarr; `Parry` (MU) &rarr; `Parry` (MU) &rarr; `Heavy`
    - `Light` &rarr; `Parry` (N) &rarr; `Heavy` &rarr;  `Heavy`
    - `Heavy` &rarr; `Grab` &rarr; `Heavy` &rarr; `Heavy`
    

### Special Move

- Requires hit to take effect: Yes
- Effect: Double knockback.

## Agility Character

### Combo Paths

- Focus move: `Light`.
- Combo Table:

    <table>
        <tr>
            <th rowspan=2>Last Move</th>
            <th colspan=2 style="text-align: center">Next Move</th>
        </tr>
        <tr>
            <th>Was last move an opener, mix-up, or used after special?<br />(i.e. Fresh?)</th>
            <th>Else</th>
        </tr>
        <tr>
            <td><code>Light</code></td>
            <td><code>Grab</code></td>
            <td><code>Light</code></td>
        </tr>
        <tr>
            <td><code>Heavy</code></td>
            <td><code>Light</code></td>
            <td><code>Light</code></td>
        </tr>
        <tr>
            <td><code>Parry</code></td>
            <td><code>Light</code></td>
            <td><code>Grab</code></td>
        </tr>
        <tr>
            <td><code>Grab</code></td>
            <td><code>Heavy</code></td>
            <td><code>Light</code></td>
        </tr>
    </table>

- Combo Diagram:

    [[/images/AgilityComboDiagram.png|Agility combo diagram]]

- Example sequences:

    *(MU) = Mix-up hit; (N) = Normal hit, combo dropped*
    
    - `Parry` &rarr; `Light` &rarr; `Light`
    - `Parry` &rarr; `Heavy` (MU) &rarr; `Light` &rarr; `Grab` &rarr; `Light`
    - `Parry` &rarr; `Heavy` (N) &rarr; `Heavy` (MU) &rarr; `Light` &rarr; `Light`

### Special Move

- Requires hit to take effect: No
- Effect: Special is usable again for free for the next two turns, and special gain is disabled until it is used again or effect expires.

## Finesse Character

### Combo Paths

- Focus move: `Grab`.
- Combo Table:

    <table>
        <tr>
            <th rowspan=2>Last Move</th>
            <th colspan=2 style="text-align: center">Next Move</th>
        </tr>
        <tr>
            <th>Was last move an opener, mix-up, or used after special?<br />(i.e. Fresh?)</th>
            <th>Else</th>
        </tr>
        <tr>
            <td><code>Light</code></td>
            <td><code>Light</code></td>
            <td><code>Grab</code></td>
        </tr>
        <tr>
            <td><code>Heavy</code></td>
            <td><code>Grab</code></td>
            <td><code>Grab</code></td>
        </tr>
        <tr>
            <td><code>Parry</code></td>
            <td><code>Light</code></td>
            <td><code>Heavy</code></td>
        </tr>
        <tr>
            <td><code>Grab</code></td>
            <td><code>Light</code></td>
            <td><code>Grab</code></td>
        </tr>
    </table>

- Combo Diagram:

    [[/images/FinesseComboDiagram.png|Finesse combo diagram]]

- Example sequences:

    *(MU) = Mix-up hit; (N) = Normal hit, combo dropped*
    
    - `Heavy` &rarr; `Grab` &rarr; `Grab`
    - `Heavy` &rarr; `Parry` (MU) &rarr; `Light` &rarr; `Light` &rarr; `Grab`
    - `Heavy` &rarr; `Parry` (N) &rarr; `Light` &rarr; `Heavy` (MU) &rarr; `Grab`

### Special Move

- Requires hit to take effect: No
- Effect: Lock out the opponents move from being selected again for X turns.

---

# Additional Mechanics

## Ring Out

- When getting hit a player will be knocked backwards, towards the edge of the stage.
- If a player is knocked off the stage, the opponent wins regardless of the player's health.
- The only scenario that does not result in knockback to either player is a clash.
- While a player is on their own half of the stage, they will have a 2x multiplier applied to the knockback they transmit, allowing the player to more quickly retake neutral stage position.

    [[/images/KnockbackExample.png|Knockback example]]