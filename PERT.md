```mermaid

flowchart LR

MVP("`**Minimum Viable Product**`")
S2("`**Product Stage 2**`")
Z("`**Final project delivery**`")
MVP --> S2 --> Z

classDef critical stroke:#f00

start("`**Start**`")

subgraph Administration
doc(Documentation development)
pert(Pert Chart)
risk(Risk analysis)
sprint(Sprint documentation)
meet(Meeting documentation)
end
start --> doc --> pert & risk & sprint & meet --> MVP

subgraph Early Development
earlyA(Work on basic board structure)
earlyB(Game Logic)
earlyD(Mockup Graphics, basic implementation)
earlyC(Graphics)
earlyE(Learn Godot)
click earlyE "https://codeberg.org/goblin_code/risk/issues/4" "Issue 4"
end
start --> earlyA --> earlyB & earlyD
earlyD & earlyB --> earlyC
start --> earlyE --> earlyD & earlyB
%% Player interaction
subgraph Player Interaction
H(Timer)
F(Basic AI)
L(Advanced AI)
end
earlyB --> F
earlyC --> H --> MVP
F --> L --> S2
F --> MVP

subgraph Advanced Graphics
graphA(3D)
graphB(Simulated dice rolling)
graphC(Menus and tutorial)
graphD(Cards)
graphE(UI):::critical
end
earlyC --> graphA & graphB & graphC & graphD
earlyC --> graphE
graphC & graphD & graphE --> MVP
graphB & graphA ---> S2



subgraph Game Variations and customisation
M(Game Variations)
N(Game Customisation)
end
earlyB --> M --> S2
earlyB --> N --> S2

```