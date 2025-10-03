# Problem
From Hofstra CSC270

Write a program to solve the Cannibals and Missionaries problem: (http://www.cs.rmit.edu.au/AI-Search/Courseware/Slides1/03Example/03aCannibals/)

Three cannibals and three missionaries come to a crocodile infested river. There is a boat on their side that can be used by either one or two persons. If cannibals outnumber the missionaries at any time, the cannibals eat the missionaries. How can they use the boat to cross the river so that all missionaries survive ?

A legal move is one which involves moving up to two people to the opposite bank, (such that cannibals don't outnumber missionaries on either bank)

---
## Breadth First Search (BFS)
![BFS](./BFS.png)

## Depth First Search (DFS)
![DFS](./DFS.png)

## Iterative Deepening Search (IDS)
![IDS](./IDS.png)

## A*
### Score nodes based on amount of people on left side of river
![A* 1](./AStar.png)

### Score nodes as infinity if canibals eat missionaries, else 1
![A* 2](./AStar2.png)
