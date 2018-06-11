# 'Hard' Model
* Persistence Layer                CU
*           1       -- > MU                --> ALU_1
*           2       -- > MU                --> ALU_2
*           . 
*           .
*           n       -- > MU                --> ALU_n
  
# 'Virtual Model (Done in Software w/th GPUs)
* Persistence Layers            CU
*           1   (virtualised RAM_unit_01)   --> ALU_1
*           2   (virtualised RAM_unit_02)   --> ALU_2
*               (virtualised RAM_unit_..)   --> ALU_3
*           . 
*           .
*           n   (virtualised RAM_unit_0n)   --> ALU_n

# STM

The extensive use of 'STM' for 'memory'-intensive instructions is required to for these above models to work.

In other words, we would not only need a 'functional-style' type of programming language to make this work, we use more accurately need an 'expressive' and 'declarative' type of 'object-agnostic' type of laguage to make this a reality. APL, FL and Clojure are one of the very few languages that can truly achieve this.                        


