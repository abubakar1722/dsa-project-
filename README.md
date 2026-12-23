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
<img width="855" height="467" alt="image" src="https://github.com/user-attachments/assets/61425451-660f-4683-b79b-38e211bad7ca" />
<img width="848" height="470" alt="image" src="https://github.com/user-attachments/assets/b207d639-0e95-4c64-8570-10e9960224f4" />
<img width="848" height="472" alt="image" src="https://github.com/user-attachments/assets/a3499b1a-2326-4a82-9fbf-c310e1fb733c" />



