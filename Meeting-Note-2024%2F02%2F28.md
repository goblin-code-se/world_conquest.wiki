| Team Number | Names of members present | Meeting format | Date and time | Meeting co-ordinator |
| --- | --- | --- | --- | --- |
| 6 | 4 | Face-to-face | 2024/02/28, 13:00 - 15:00 | Jo Burnett |

### Matters from last meeting

- Implementation of dice rolls
- ~~Implementation of map~~
- Work on dice roll scene
- Dice combat comparison
- ~~Ask Mr Raffles about creative liberties with board tomorrow~~
- Different types of dice for attackers/defenders

### Issues discussed this meeting

- Implementation of UI
- Data structure involved in breadth-first search

### Decisions agreed this meeting

- Graph data structure needs reworking
  - Needs better type hinting
  - Clarification is needed on what `vertices` variable exactly means
    - If this means "nodes", rename as such to `nodes`
- UI must be merged ASAP

##### Tasks for first sprint (third week):

###### John
- ~~Implementation of graph~~
- ~~Work on visualisation of edges of graph~~
- Weighted edges for network flow AI (later)
- Refactor graph code
  - Clarification is needed on what `vertices` variable exactly means
    - If this means "nodes", rename as such to `nodes`
  - Implement better type hinting
    - Hints need to be specified on all variable definitions and method arguments
    - Arrays should also have the type they contain stored, e.g. `Array[String]`

###### Finn
- ~~Design concepts~~
  - ~~Art for map~~
  - ~~Papercut icons for troop types~~
    - ~~Soldier~~
    - ~~Cavalier~~
    - ~~Artillery~~
- ~~UI practice in GDScript~~
- Initial board design mockup

###### Ricardo
- Work on player interaction
    - Turns
      - Show each player in UI/console
      - End turn 

###### Mei
- PR review
- Code cleanup for pull requests
- Improve breath-first search algorithm for graph
- **If John is busy:**
  - Implementation of graph
  - Work on visualisation of edges of graph
  - Weighted edges for network flow AI 
 
###### Charlie
- ~~Add bounds to dice roll board scene~~
- Add mock board to dice board scene
- ~~Tweak parameters for more realistic die physics~~

###### Jo
- Lead and manager
- Help people use git and send PRs
- Tweak UI
  - Change art assets (maybe)
- Merge as many branches as possible for presentable main project

### Date of next meeting

#### 2024/03/06