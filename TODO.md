# Things we don't have that are in the mark scheme

- Evidence of software testing
- Adequately clear and conventional requirements documentation
- An end-of-project group report
- Fully implemented and crystal clear docstrings for each class and each method


### **Current scores for each marking category (estimated by Finn)**
| | |
| -- | -- |
| Planning docs | 3/5 |
| Meeting notes | 3/5 |
| Sprint docs | 4/10 |
| Design docs (high level) | 2/5 |
| Design docs (low level) | 3/5 |
| Software docs | 4/5 |
| **Testing docs (Mei still needs to do)** | 0/10 |
| Code | 20/50 |
| **Group report (Finn still needs to do)** | 0/5 |






## Game functionality temporary to-do list (by Ricardo)
### Standard game functionality
- [ ] Game initialization (divided for each player.)
	- [ ] Each player starts rolling a dice and that decides the order in which they will choose a territory.
	- [ ] Ownership divided between all the players
	- [ ] Each player choosing or being assigned a territory
	- [ ] Predefined number of troops for each player to place at the beginning
		- [ ] Dependant on number of players
- [ ] Game-play
	- [ ] Reinforcements to the troops of each player based on number of territories control, continents controlled, and sets of cards they trade in.
	- [ ] Dynamics of attack
	- [ ] Fortification at the end of turn
- [ ] Dice-rolling mechanics
	- [ ] Full mechanics of the 3D rolling dice (ugh)
	- [ ] Both the attacker and defender roll dices.
	- [ ] Armies removed based on results
	- [ ] Rules for maximum number of dices that can be rolled by each at that point.
- [ ] Cards system
	- [ ] Deck of territory cards to be drawn at the end of each turn (if player conquered at least one territory.)
	- [ ] functionality for players to turn in sets of cards for additional troops.
- [ ] Player actions
	- [ ] Player should be able to choose a certain number of troops from one territory to another (fortification)
	- [ ] Player should be able to choose with how many troops to attack from one territory to another
- [ ] UI
	- [ ] Game initialization (divided for each player.)
		- [ ] Predefined number of troops for each player to place at the beginning
			- [ ] Dependant on number of players
		- [ ] Game start screen
			- [ ] Add new player button (save the name, assign a number according to whether it was the first to be added)
			- [ ] Each player rolls a dice. Save value for deciding the order where territories will be chosen.
			- [ ] ! Could include the functionality of adding graphics here (though less important), where each player can upload a photo of them that will be shown as their pfp
	- [ ] End turn button
		- [ ] Validate that all necessary actions (fortification, card drawing, etc. have been completed before ending the turn)
	- [ ] Exit buttton
	- [ ] Go to next phase of turn button
	- [ ] Display current troop numbers on each territory
	- [ ] Indicate the current player and their available actions (# of attacks left (in that same attack), troops to deploy)       
    - [ ] Ability to change the name of the country.
		- [ ] Make sure the name is unique across the board.
	- [ ] Ability to edit the paths between countries (I suppose, before the start of the game)
		- [ ] Mainly adding new paths
		- [ ] Could delete paths if it is linked to somewhere else already somehow.
- [ ] Victory conditions/checking
- [ ] AI player
- [ ] "Uploading graphics assets" "Graphics uploaded to the game instead of everything being hardcoded"????? (quentin raffles requirement) (mainly for cards appearance)
- [ ] Testing

### Extra game functionality

- [ ] Mission cards (win immediately if conditions satisfied) (all of this require specific checking, both of conditions satisfied and whether the user received X card)
	- [ ] Capture Europe, Australia and one other continent
	- [ ] capture Europe, South America and one other continent
	- [ ] capture North America and Africa
	- [ ] capture Asia and South America
	- [ ] capture North America and Australia
	- [ ] capture 24 territories
	- [ ] destroy all armies of a named opponent (define by number of player, but output by corresponding name of the player) or, in the case of being the named player oneself (checking), to capture 24 territories
	- [ ] capture 18 territories and occupy each with two troops