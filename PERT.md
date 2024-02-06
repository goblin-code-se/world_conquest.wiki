```mermaid

flowchart LR

MVP("`**Minimum Viable Product**`")
S2("`**Product Stage 2**`")
Z("`**Final project delivery**`")
MVP --> S2 --> Z

start("`**Start**`")

subgraph Administration
doc(Documentation development)
end
start --> doc --> MVP

subgraph Early Development
earlyA(Work on basic board structure)
earlyB(Game Logic)
earlyC(Graphics)
earlyD(Mockup Graphics, basic implementation)
end
start --> earlyA --> earlyB & earlyD
earlyB & earlyD --> earlyC

%% Player interaction
subgraph Player Interaction
H(Timer)
F(Basic AI)
L(Advanced AI)
end
earlyC --> H --> MVP
earlyB --> F
F --> L --> S2
F --> MVP

subgraph Advanced Graphics
graphA(3D)
graphB(Simulated dice rolling)
graphC(Menus and tutorial)
graphD(Cards)
graphE(UI)
end
earlyC --> graphA & graphB & graphC & graphD & graphE
graphC & graphD & graphE --> MVP
graphB & graphA ---> S2



subgraph Game Variations and customisation
M(Game Variations)
N(Game Customisation)
end
earlyB --> M --> S2
earlyB --> N --> S2

```