# Idea


##Introduction
- Mark each position of the board as a graph where each graph is connected.
- Each vertex can be written as `2 <= deg(v) <= 4`

##Opponent Algorithm
- Initialize a queue which stores the vertices that determines the position that the computer will target.
- If the queue is empty, the it will find any random position to hit.
- If the queue is non-empty then it will dequeue the position on the queue and hit that position.
- The queue is filled by applying **BFS** whenever the queue hits a target. 
- All unvisited nodes are added to the queue.

## Opponent Hit Position Pseudo-Code
```
1. if(q.isEmpty)
2.     pos = Random.var(x,y)
3. else
4.     pos = q.dequeue()
```
