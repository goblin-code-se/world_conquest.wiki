```mermaid
erDiagram
    GUI     ||--|| Board : draws
    GUI     ||--|{ Dice : draws
    Board   ||--|{ Territory : contains
    Player  ||--|{ Territory : owns
    Board   ||--|{ Dice : rolls
    TurnTracker ||--|{ Player : contains
```