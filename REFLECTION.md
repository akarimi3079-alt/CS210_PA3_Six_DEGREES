# PA3 Reflection

## 1. The [] trap

Using `index_[name]` for a missing name would automatically insert that name with a value of 0. This would cause the program to incorrectly treat the unknown person as vertex 0. It would also increase the size of the hash table even though no new person was added to the graph. Using `count()` and `at()` prevents this problem. The const helper would also need to be changed to allow the insertion.

## 2. Two shortest paths

The program prints Kai -> Luz -> Milo -> Nia. This happens because new neighbors are inserted at the front of the adjacency list, so Kai visits Luz before Jade. BFS records the first parent when it discovers a vertex and does not replace it later.

## 3. BFS or DFS

BFS is better for finding the shortest path because it visits people in order of their distance from the starting person. DFS can follow a longer path before finding a shorter one. For example, if the edges are A-B, B-C, C-D, and A-D, DFS might follow A-B-C-D instead of taking the direct path from A to D.

## 4. Big O

Degrees of separation takes O(V + E) because BFS visits the vertices and edges. Hash table lookups take O(1) on average.

Loading the network takes O(P + F) for the hash table operations on average. If all names collide, these operations can take O(P² + FP). The loader also checks adjacency lists for duplicate friendships, so the full loading process can take up to O(P + FP) with average constant-time hash lookups. These bounds assume names have constant length.

## 5. Double pointers

Both are arrays of pointers. The `Scene**` choices array points to scenes, while `Node<int>** adj_` points to the heads of linked adjacency lists. The adjacency array has one position for each possible vertex. Each friendship is represented by two linked nodes because the graph is undirected.

## 6. My network

The network represents a fictional community with an astronomy team and a gardening team. It contains 17 people, 18 friendships, and two connected groups.

When I tested the network, Nova and Astra were eight degrees apart. Atlas was suggested as a friend for Nova because they have two mutual friends. The two connected groups contain 10 and 7 people.

One interesting observation from the test was that Nova and Atlas had two mutual friends even though they were not directly connected.

## Extra Credit: Hash Report

### Sample Network (macOS)

Names: 17  
Buckets: 23  
Load factor: 0.73913

Bucket 0: ## Ava Eli  
Bucket 1: # Dani  
Bucket 5: # Jade  
Bucket 6: # Ivan  
Bucket 7: # Milo  
Bucket 8: # Priya  
Bucket 9: # Luz  
Bucket 11: ## Cruz Kai  
Bucket 15: ### Ben Fatima Gus  
Bucket 17: # Nia  
Bucket 18: # Quinn  
Bucket 21: ## Hana Omar

Longest chain: 3

### Custom Network (Linux g++)

Names: 17  
Buckets: 29  
Load factor: 0.586207

Bucket 0: # Fern  
Bucket 3: # Iris  
Bucket 4: # Wren  
Bucket 5: # Astra  
Bucket 11: ## Vega Reed  
Bucket 12: # Lyra  
Bucket 15: ## Nova Echo  
Bucket 18: # Atlas  
Bucket 19: ## Mira Sol  
Bucket 20: # Sage  
Bucket 23: # Luna  
Bucket 24: # Cove  
Bucket 25: # Orion  
Bucket 28: # Flint

Longest chain: 2

### Rehashing Experiment (macOS)

I created a temporary copy of the network's people and added six new people to the original 17, bringing the total to 23. At 23 names, the hash table had 23 buckets and a load factor of 1.

After adding one more person, the total increased to 24 names. The number of buckets increased to 47, and the load factor decreased to 0.510638.

This experiment shows that rehashing increases the number of buckets and redistributes the names, helping maintain efficient hash table operations.