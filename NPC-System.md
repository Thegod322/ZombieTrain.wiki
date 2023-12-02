# NPCs
Inheritance from Character System: All NPCs will utilize the base functionalities of the Character system, ensuring consistency in basic actions like movement, interaction, and basic behaviors.

### Behavioral States
NPCs will have 4 primary states, each state dictates their actions and decision-making processes.
* Idle
  * In this state, NPCs engage in various activities within their current environment (Train or Station). This includes interacting with built elements from the "Interior" category, such as sitting on chairs, using crafting stations, or engaging in leisure activities like playing billiards. The Idle behavior contributes to the liveliness of the game world.
* Combat (This state has two sub-states)
  * Defending
    * NPCs maintain distance from enemies, focusing on survival and eliminating threats from a safe distance.
  * Attacking
    * NPCs aggressively engage enemies, prioritizing offensive actions over personal safety.
* Panic
* Productive. 
  * NPCs in this state are tasked with specific objectives. For example, building a workbench which involves:
    * Gathering resources.
    * Transporting resources to the construction site.
    * Repeating the resource transport until sufficient materials are gathered.
    * Assembling the workbench.
### Mood
* Mood gives passive Buffs/debuffs
* Mood have 5 levels 
  * +2 Very High
    * Buffs /Move speed/Building speed/ Accuracy / Increase Hp
  * +1 High
    * Buffs /Move speed/ Increase Hp
  * 0 Neutral
  * -1 Low
    * DeBuffs /Move speed/Increase Hp
  * -2 Very low
    * Debuffs /Move speed/Building speed/ Accuracy / Reduce Hp
* If mood is very low NPC´s can start rebelion
  * Some Npc's will become enemies and will start destroying the train and killing other npc's or characters
### Hunger
* each Npc´s consume food each day
* If there is no food, Mood will decrease
* When NPC´s Are mobilized they consume x3 of food
## Humans
* NPC´s can grab tools or weapons and use them
* NPC's can throw items they pick up (Characters included)

## Zombies
### Attack Types

* Normal Attack: Causes HP damage and has a knockback effect on the character.
* Grab: Restricts character movement and actions. A maximum of four zombies can grab a character simultaneously, with each additional zombie reducing the character's movement speed.
### Zombie Types

* **Common Zombie**:

  * Characteristics: Slow, traditional zombie appearance.
  * Behavior: Prefers normal attacks.
  * Role: Standard enemy that presents a basic level of threat.
* **Fast Zombie**:

  * Characteristics: Faster than a character, less durable.
  * Behavior: Favors grab attacks.
  * Role: High-speed threat that requires quick player reactions.
* **Fat Zombie**:

  * Characteristics: Larger size, moves at the speed of a common zombie.
  * Special Attack: Rolling attack that damages everything in its path, followed by a brief stun period.
  * Role: A heavy, area-of-effect enemy that can disrupt player positioning.
* **Spider Zombie**:

  * Characteristics: Spider-like agility, can jump long distances.
  * Special Attack: Landing on a character inverts their controls and initiates a grab.
  * Role: Disorienting and trapping players, creating chaotic combat scenarios.
* **Night Zombie**:

  * Characteristics: Only appears at night, faster and stronger, with a jumping ability.
  * Special Traits: Stuns players on landing, vulnerable to UV light which also causes damage.
  * Role: Night-specific enemy increasing the difficulty and introducing new combat dynamics.

# Brainsotmring 
Write here your ideas about the NPC's System
1. _Write here_
