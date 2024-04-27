```mermaid

flowchart LR

MVP("`**Minimum Viable Product**`"):::critical
S2("`**Product Stage 2**`"):::critical
Z("`**Final project delivery**`"):::critical
S2 --> Z

classDef critical stroke:#f00

start("`**Start**`"):::critical

subgraph Administration
doc(Documentation development)
pert(Pert Chart)
risk(Risk analysis)
sprint(Sprint documentation)
meet(Meeting documentation)
end
start --> doc --> pert & risk & sprint & meet --> MVP

subgraph Early Development
earlyA(Board structure)
earlyB(Game Logic):::critical
earlyD(Mockup Art)
earlyF(Programmer Art UI)
earlyG(Simulated dice rolling)
earlyH(Player Interaction)
end
start --> earlyG & earlyA & earlyB & earlyF & earlyD 
earlyA --> earlyH

%% Player interaction
subgraph Player Interaction
H(Timer)
F(Basic AI):::critical
L(Advanced AI):::critical
end
earlyB & earlyG --> F --> MVP --> L --> S2
H --> MVP 
earlyH --> H & F

subgraph Advanced Graphics
graphC(Menus and tutorial)
graphD(Cards)
graphE(Clean UI)
graphA(Fun dice interactions)
end
earlyF & earlyD --> graphE --> MVP --> graphC & graphD & graphA --> S2

subgraph Game Variations and customisation
M(Game Variations)
N(Game Customisation)
end
MVP --> M & N --> S2
```