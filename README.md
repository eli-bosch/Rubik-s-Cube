# Rubik-s-Cube
3 Dimensional Rendering of Rubik's cube with optimal solve, utilizing the concept of "God's Number" (20), the theoretically maximum number of moves needed to solves any 3x3 Rubik's cube.


###
U, U'
D, D'
R, R'
L, L'
F, F'
B, B'

12^20 possible moves before optimization. Possible optimizations include, no reversing previous moves (11^20), scrambling solved cube for 5 moves all permutations and moves in cache (11^5 cache and 11^15 computations). Still need to think about data stuctures, and what algorithms to perform on them.

Contigous array storage: arr[54] //First 9 entries for Down, next 9 for Upper, etc.

Could utilize reinforcement learning.

