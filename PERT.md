```mermaid

flowchart LR

MVP("`**Minimum Viable Product**`")
S2("`**Product Stage 2**`")
Z("`**Final project delivery**`")
S2 --> Z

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
earlyC(Graphics)
earlyD(Mockup Graphics, basic implementation)
earlyE(Learn Godot)
end
start --> earlyA & earlyE --> earlyB & earlyD  --> earlyC

%% Player interaction
subgraph Player Interaction
H(Timer)
F(Basic AI)
L(Advanced AI)
end
earlyB --> F --> MVP --> L --> S2
earlyC --> H --> MVP 

subgraph Advanced Graphics
graphA(3D)
graphB(Simulated dice rolling)
graphC(Menus and tutorial)
graphD(Cards)
graphE(UI):::critical
end
earlyC --> graphC & graphD & graphE --> MVP --> graphA & graphB --> S2

subgraph Game Variations and customisation
M(Game Variations)
N(Game Customisation)
end
MVP --> M & N --> S2
```