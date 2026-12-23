# dsa-project-
Railway reservation and PNR search engine in C++ that benchmarks a Dynamic Array, Singly Linked List and Binary Search Tree, all built from scratch, for time and memory.
# Railway Reservation and PNR Search

Railway reservation system in C++ that compares a Dynamic Array,
Singly Linked List and Binary Search Tree, all built from scratch.

## Features
- Book and cancel tickets, with automatic waiting-list promotion
- Search by PNR
- Generate and load a 100,000-record synthetic dataset
- Benchmark time and memory at 10k, 25k, 50k and 100k records

## How to run
```
g++ -O2 main.cpp -o railway
./railway
```
On Windows, run `railway.exe` instead.

## Results at 100,000 records
| Structure | 10,000 searches (ms) | 10,000 mixed operations (ms) |
|---|---|---|
| Array | 890.14 | 838.60 |
| Linked list | 1723.44 | 2106.28 |
| BST | 6.53 | 5110.52 |

Measured on a Linux virtual machine (g++ 13.3, -O2) with a test
harness. Timings vary by computer.
