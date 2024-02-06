```mermaid

flowchart LR
 A(Work on basic board structure) -- 0,1 --> B(Game logic)
 B --> C(Graphics)
C --> D(3D)
C --> E(Simulated dice rolling)
B --> F(AI)
C --> G(Menus and tutorial)
C --> H(Timer)
C --> I(Cards)
A -- 0,1 --> J(Mockup Graphics, basic implementation)
A -- 0,1 --> K(Documentation development)

J --> C

K --> Z(Project delivery)
F & C & G--> Z
E & D & H & I -.-> Z
```