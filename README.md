# Smart Delivery Route Planner

## Problem Statement
Design a system to optimize delivery routes based on delivery priority
and minimum travel distance.

## Rules Followed
1. High-priority deliveries are completed before medium and low.
2. Route minimizes total distance.
3. Same-priority deliveries follow input order.

## Features
- Dynamic user input for locations and priorities
- Priority-based route planning
- Distance minimization using greedy approach
- Browser-based graphical interface

## Example Input
Locations:
(0,0) High  
(2,3) Medium  
(5,1) High  
(6,4) Low  
(1,2) Medium  

## Example Output
Optimized Route:
(0,0) → (5,1) → (2,3) → (1,2) → (6,4)  
Total Distance ≈ 12.73 units

## Technology Used
- HTML
- JavaScript
- GitHub

## AI Tools Used
Perplexity was used to:
- Understand routing logic
- Design priority-based sorting
- Implement distance calculations
- Improve documentation clarity
