
# The train
The train is the essential system of the game and also the main protagonist. All the game design decision needs to be based around the train adventure, management and interaction
## Controls & Interactive elements
* **Map**
  * Watch the map
* **Horn**
  * Makes Sound and attrackts nearby zombies
* **Controls**
  * Speed lever
Does have 4 speed levels (-1,0,1,2)
  * Direction lever 
Does have 3 levels and choses the direction where the train will rotate (Left,0,Right)
* **Binoculus**
  * allows the user to watch further, much more than with normal camera 
* **Oven**
  * It's a resource container
  * Burns the resources that are inside it 
  * When the resource is inserted into the oven it disappears and gives + Fuel to the train
  * Train consumes fuel and powering up the generator and the Engine
* **Engine**
  * Consumes the fuel and converts it into the Speed
  * Fuel is consumed in proportion of stats and Chosen Speed level
  * Stats 
    * Max fuel consumption
    * Max Speed
    * Max Carring weight
* **Generator**
  * Generator consumes Fuel from the oven over time, depending on the total train consumption
  * Converts fuel into electricity and powers up the train
* **Emergency stop**
  * When pressed, train stops rapidly.
  * While emergency stop, the train recieves damage
* **Revive Machine**
  * Players can insert the corpse of an NPC or player into it and revive 
  * Consumes Electricity
* **Sonar**
  * Scans the nearby are 
  * All the detected objects appear as dots on the screen
  * Consumes electricity
* **Radio**
  * Radio automatically catches nearly signas
  * Signals
    * Music Station
    * Emergency message
    * Encrypted message
* **Snowpiercer** 
  * Is used for clearing the path of the train, Each collision with objects deals damage to the Snowpiercer
  * Can be upgraded
  * Does have Hp
    * if it breaks, changes it's model for destroyed one and all the front damage will be recieved by the engine 
  * Can be rapaired 
* **Canon**
  * Can be possesed by the player
  * Shoots big projectiles which deals damage in area 
  * Can be used to clear the path 
  * Can be Upgraded 
* **Crane**
  * Crane is based on the top of the train 
  * Can be lost if the final wagon is destroyed 
  * Can be possesed by the player 
  * Controls 
    * Grab / release
    * Left / right 
    * Up / Down 
  * Crane Can move all over the train. The Train upside does have special platform for the crane movement
* **Stairs**
  * Can be used by player or NPC to climb to the roof of the train
* **Fire extinctor place**
  * Contains the fire extinctor 
  * Is used for shuting down the Fire 
  * Player can Take and return the extinctor 
  * Extinctor recharges while train repair on the station 
  * Each Wagon does have the extinctor place by default
* **Electricity Shield**
  * Can be broken 
  * Can be repaired
  * While broken, doesnt connect generator with the restant shield 

## Properties
* Engine 
  * Types
    * Tesla
      * Consumes electricity 
    * Steam
      * Consumes Every type of fuel
    * Fuel 
      * Consumes Industial Fuel
    * Atomic 
      * Consumes Uranium piles as fuel
* Fuel capacity 
  * Depends on the level of the oven
* Weight
  * Wieight is calculated from the Wagons
  * Affects the train acceleration and Slowing.
  * Bigger is the Weight of the train it will be more difficult to stop and start the train
* Hp system
  * Train head follows the Hp logic of the wagons
* Speed
  * Max Speed 
  * Current speed
  * Movement Level
  * Acceleration
  * Fuel Consumption rate

# Wagons
Wagons are the parts of train which combined will make a train
* Wagos are made of modules placed on the grid  
* Wagons does have standartiside area of A x B Cells
* Players can place objects inside of the Wagons
* Objects, Npc´s, Zombies and resources entering the Wagons, becomes train´s propiety.
## Properties
* HP
  * 4 States (Hp bars) of the durability 
    * Normal
    * Damaged
    * Nearly Broken
    * Broken   
  * Characters can repair the Wagon inside the stage it is. 
  * If the wagon goes from normal to damaged State it can be repaired 100% only on the station.
* Types
  * HandMade
  * Raider
  * Union 
  * Common 
* Role
  * Storage
  * Kitchen
  * Engineering
  * Living 
  * Entertaiment
  * Shooring range
  * Farm
  * Animal Keep
  * Armory
  * Generator room
  * Hospital 
  * Empty
* Weight 
  * Each Wagon does have weight 
  * The interior of the wagon doesnt have weight
* Capacity
  * Construction cells
  * Living Space  
# Electricity
* The electricity can be obtained via the Generator
* The interior building in the wagons can consume electricity 
* Electricity is generated in the beggining of the train and is connected with other wagon through electricity shield 
* If one of the electricity shield is broken, the electricity wont go further to next wagon


# Brainsotmring 
Write here your ideas about the train system
1. _Write here_


