# Memory Leakage Check

There are two common commands in Linux to check the free/used memory:
1. top - Provide a view of process activity in real time
2. free - Display the amount of free and used system memory

A easier way to check if the system having memory leakage problem, using above commands and check if the free memory are decreasing. 

_Free showed by <free> in column **Mem** are not include the cached,  just check free in the column **-/+ buffers/cache**._

# Reference
https://blog.gtwang.org/linux/linux-cache-memory-linux/