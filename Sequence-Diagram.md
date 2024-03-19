```mermaid
sequenceDiagram
    actor User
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