# Combat System

Combat in **Cults of the Sea** is a turn-based tactical system focused on positioning, initiative management, and strategic decision-making.

Battles take place whenever the player engages with hostile factions. Before combat begins, players must organize their crew and decide how to position each character on the battlefield.

## Battle Preparation

At the start of every battle, each character must be assigned to one of three combat lanes:

![Lane selection](https://github.com/mcgrac/Project_2/blob/main/Images/selecting_lane.png)

### Front Lane

The front lane is the first line of defense and is designed to absorb the majority of incoming attacks.

### Side Lane

The side lane occupies the middle position and serves as a flexible role between offense and defense.

### Back Lane

The back lane is the safest position on the battlefield and is typically reserved for characters that benefit from remaining protected.

The positioning of characters plays an important role throughout the battle, as it affects both the bonuses granted by the ship and the amount of protection a character receives from their allies.

## Ship Bonuses

Each lane receives different bonuses provided by the player's ship.

These bonuses become stronger as the ship is upgraded during the adventure, making ship progression an important aspect of combat preparation.

Because of this system, choosing where to place each character becomes a strategic decision before every encounter.

## Coverage System

Characters positioned behind their allies benefit from additional protection.

When an enemy attacks a target, the damage received depends on how many allied characters are standing between the attacker and the target.

* Characters in the Front Lane receive the full amount of damage.
* Characters in the Side Lane receive damage reduction while the Front Lane character remains alive.
* Characters in the Back Lane receive the greatest protection when both the Front Lane and Side Lane characters are still standing.

As characters are defeated, the protection provided by the formation gradually decreases.

This system encourages players to carefully consider their team composition and positioning before entering combat.

## Initiative System

![Battle](https://github.com/mcgrac/Project_2/blob/main/Images/Battle.png)

Combat progresses through a sequence of rounds, referred to as **ticks**.

At the beginning of each tick, every character generates initiative.

Characters must accumulate enough initiative to act during that tick. Those who do not reach the required threshold must wait until a later round before taking their turn.

Once all initiative values have been calculated, eligible characters are sorted from highest initiative to lowest initiative.

Actions are then performed following this order.

## Taking Actions

When a character's turn arrives, the player may choose one of the abilities available to that character.

Abilities can have different purposes, including:

* Damaging a single enemy.
* Damaging multiple enemies.
* Supporting allied characters.
* Healing allies.
* Applying temporary effects and enhancements.

Each action consumes initiative, meaning that the timing and choice of abilities can significantly affect the flow of battle.

## End of the Tick

After every eligible character has completed their action, the current tick ends.

A new tick then begins:

1. Initiative is generated again for all characters.
2. Characters are checked against the initiative threshold.
3. Turn order is recalculated.
4. Characters perform their actions.

This cycle repeats until one side has been defeated.

## Defeat and Progression

Defeating enemy forces rewards the player with resources that can be used to strengthen their crew and prepare for future encounters.

Unlike many RPGs, the game does not immediately end when party members fall in battle. Instead, the player's ship suffers damage whenever the crew is defeated.

The adventure only ends when the ship's durability is completely depleted, making ship management just as important as character survival.
