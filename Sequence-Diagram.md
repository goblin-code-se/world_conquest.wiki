```mermaid
sequenceDiagram
    actor User
    loop Placing troops
        GUI ->> User: Indicate troop placement
        User ->> GUI: select territory
        GUI ->> User: ask how many troops
        User ->> GUI: give amount of troops
        GUI ->> Territory: .add_troops(number of troops)
        GUI ->> User: reflect change
        end
    GUI ->> User: indicate attack phase
    loop Attacking
        alt select a territory
            User ->> GUI: select territories
            GUI ->> Territory: .attack(territory1, territory2, units) 
            Territory ->> Territory: .attack(territory, units)
            Territory ->> GUI: .update()
            GUI ->> User: reflect change
        else skip
            User ->> GUI: skip
            GUI ->> User: reflect change
        end
    end
    GUI ->> User: indicate movement phase
    alt move units
        User ->> GUI: select territories
        GUI ->> Territory: .move(territory1, territory2, units)
        Territory ->> Territory: .move(territory, units)
        Territory ->> GUI: .update()
        GUI ->> User: reflect change
    else skip
        User ->> GUI: skip
        GUI ->> User: reflect change
    end
```