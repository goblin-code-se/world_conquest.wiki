# Risk Analysis

![Risk Matrix](riskmatrix.png)

## Risk Chart

| Scenario | Affects | Likelihood | Impact | Mitigation | Has this occurred? | Mitigation monitoring |
| --- | --- | --- | --- | --- | --- | --- |
| Client changes requirements | Project, requirements | Very Likely | Moderate | Structure project and its code to be as extendable as possible, in anticipation for new unexpected features to be added | No | N/A for now |
| Team member is taken ill | Project, people | Possible | Serious | Appoint members of team to pick up slack from missing member's role | No | N/A for now |
| Team member accidentally commits to main in repo | Project | Likely | Moderate | Instil clear access rights for team members, and distinguish from team leader, who will approve and deny pull requests. Alternatively, use project history to revert incorrect changes | No | N/A for now |
| Team member accidentally force pushes to main and wipes history of repo | Project | Unlikely | Catastrophic | Instil clear access rights for team members, and distinguish from team leader, who will approve and deny pull requests | No | N/A for now |
| Team member takes idea\asset without citing source | Project, people | Likely | Serious | Cite URLs or include a written explanation in all code and documentation stating where the idea or asset was taken from | No | N/A for now |

##### Alternative Risk Matrix:
https://excalidraw.com/#room=1851bcfc9176792aff9a,kMrRJ1w7mM6gC4j7od8n8w