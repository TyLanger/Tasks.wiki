# Task List

## Air Kills
Get 3 kills while in the air. Kill count resets when you hit the ground so you need to get all 3 kills in one jump.

## Baby Drone (Multiplayer Only)
A baby drone is spawned for you. It starts at 1hp. Keep it alive until you leave the stage to get the reward. Multiple players can get the reward. Get the reward early if all other players' drones die and yours is the last left alive.

## Biggest Hit (Multiplayer Only)
Deal the biggest single hit. Evaluated when you leave the stage. The player who had the biggest hit gets the reward.

## Damage Multiple Targets
Damage 4 different enemies without killing them to get the reward. All 4 need to be alive at the same time. 

## Deal Damage in Time
Deal 500 damage within 5 seconds. The damage amount grows with the difficulty coefficient. The damage dealt can be from multiple attacks or aoe abilities.

## Die (Multiplayer Only)
Die to get the reward. 

## Don't Use Skill
Don't use your utility(default shift) skill for the whole stage. Evaluated when you leave the stage. Multiple players can get the reward. If all other players use their utility skill and you are the last one, you get the reward early. 

## Fail Shrine
Fail a chance shrine to get this reward. This task doesn't check if there is a chance shrine on the stage so you might not be able to complete this task.

## Far Kill
Get a kill on an enemy 70 units away from your last ground position. 

You don't actually have to be off the ground for this to count even though the description "Kill an enemy 70m from where you left the ground" might imply otherwise. If you're airborne, it doesn't use your current position, but where you left the ground.

## Farthest Away (Multiplayer Only)
Whomever is farthest away from where they spawned after 20 seconds is the winner. This one does use your current position so being in the air is fine.

## Few Elites
You need to kill the boss before you kill 10 elites. Evaluated when the teleporter boss dies. Players have an individual elites killed count so multiple players can get the reward.

This is the solo version of Fewest Elites (but this also works in multiplayer). It's not in the latest build yet.

## Fewest Elites (Multiplayer Only)
At the end of the stage, whomever killed the fewest elites gets the reward. Evaluated when you leave the stage. 

If you tie, only one player wins. Whichever player is first in the array which I don't know how you're ordered in that. Probably first to join the lobby at the start of the game.

## Find Lockbox
First to open the lockbox on the stage wins. This task only activates if someone has a rusty key. Everyone is given a key when this task start so they can open the lockbox if they find it. 

This task is a little broken with the void key. If you start the stage with a rusty key and a lockbox spawns, then you find a void key and corrupt your rusty keys, you will no longer be able to open the lockbox on this stage. That's a 'bug' in that game, not this mod. I don't know how the lockbox spawning works when one player has a void key. If the normal lockbox still spawns, those players still with rusty keys can still compete. If the player with the void key opens the void lockbox, it might work. It's untested.

## Get Low (Multiplayer Only)
Get to the lowest percent hp. This is health + shield(blue) / fullCombinedHealth. So it ignores barrier(gold). Evaluated when you leave the stage. Player who reached the lowest health is the winner. If you die, you are disqualified. Even if all other players die, you need to get to the end to get the reward. It is not given out early like some other tasks.

## Get Lucky (Multiplayer Only)
When you leave the stage, a random player is chosen to win this task.

Solo: You have a 1 in 4 chance of winning this task. Not in the latest build yet.

## Healing Item
Be the first to pick up a healing item. Completing a task and having an item inserted directly into your inventory also works. A healing item is an item tagged with ItemTag.Healing so it might be an item that gives you a shield or more max hp. I don't have a full list, but it's generally items that would be found in a healing chest.

## Kill Streak (Multiplayer Only)
Get the longest kill streak. A kill streak is the number of kills you get before taking damage. Evaluated when you leave the stage. Winner is the player who got the longest streak.

Self damage like Rex's shouldn't end your streak. Fall damage ends your streak.

## Most Distance (Multiplayer Only)
Whomever travelled the most distance this stage wins. Evaluated when you leave the stage.

## No Jump
Be the last player to jump. Evaluated when you leave the stage or when you are the last player who hasn't jumped. If multiple players don't jump for the whole stage, they each get the reward.

Jumping is when you press the space bar, not if you fall off a cliff.

## Open Chests
Be the first to open 5 chests. Multishops also count.

## Ordered Skills
Use your abilities in left-to-right order. Defaults: Left click, right click, shift, R. This task sucks so it's disabled by default. Enable it in the config if you want to see why it sucks. 

The original idea was to have this order randomized so you'd have to read the order from the task list and be the first to execute or the order was secret and you had to figure it out. But using abilities is a little inconsistent. When do you use Huntress' R? Is it when you press R to jump in the air or when you left click to select where to aim it? It's when you left click to aim it, but that isn't obvious to a player so completing this task might just be a nightmare to figure out how it works differently for each survivor (not to mention modded survivors). So the idea wasn't interesting enough to warrant the work to make it work or work well with good feedback for the player in the form of UI that lights up when you use the correct ability.

## Preon Event (Multiplayer Only)
Get the most kills with a Preon Accumulator. Evaluated when you leave the stage. Each player is given a preon, 5 fuel cells, and a soulbound catalyst to let you use the preon more. These items are taken away at the end of the stage. You get your old use item back if you had one.

## Quick Draw
Kill an enemy within 3s of it spawning.

## Start Teleporter (Multiplayer Only)
Be the one to start the teleporter and spawn the boss.

Solo: Activate the teleporter within 1 minute of the stage starting. Not in the latest build yet.

## Stay in Air
Stay in the air for 3 seconds. The time goes up with difficulty coefficient. So you need more movement items later in the game to be able to complete this.

## Use Printer
Use 2 different 3D printer. Different meaning 2 different printers on the stage. If they both happen to print out the same item, it probably works. This task does not check if there are printers on the map so you are not guaranteed to have 2 printers on the map.

## Very Best (Multiplayer Only)
Kill the most unique enemies. A beetle and a fire beetle are different enemies. "Be the very best. Like no one ever was." is a pokemon reference. Evaluated when you leave the stage.
