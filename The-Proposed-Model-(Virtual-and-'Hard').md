# 'Hard' Model
'1' Persistence Layer  (Done in Hardware with a multi-RAM-core and multi-CPU-core architecture)               
*           1       -- > MU      (CU)          --> ALU_1
*           2       -- > MU      (CU)          --> ALU_2
*           . 
*           .
*           n       -- > MU      (CU)          --> ALU_n
  
# 'Virtual' Model 
'n' Persistence Layers (Done in Software w/th GPUs and 'elastic' secondary storage systems)           
*           1   (virtualised RAM_unit_01)  (CU) --> ALU_1
*           2   (virtualised RAM_unit_02)  (CU) --> ALU_2
*               (real RAM_unit_...)        (CU) --> ALU_3
*           . 
*           .
*           n   (virtualised RAM_unit_n)  (CU) --> ALU_n

# The Third Way (Some intermediary issues)
## How About A Single CPU architecture?

## How About A Monolithic SoC?

# STM

The extensive use of 'STM' for 'memory'-intensive instructions is required for these above models to work.

In other words, we would not only need a 'functional-style' type of programming language to make this work, we would more accurately need an 'expressive' and 'declarative' type of 'object-agnostic' type of language to make this a reality. APL, FL and Clojure are one of the very few languages that can truly achieve this.   
                     


