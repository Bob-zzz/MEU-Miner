# MEU-Miner: Multi-Dimensional High Utility Sequential Pattern Mining

MEU-Miner is an efficient and scalable algorithm for mining multi-dimensional high utility sequential patterns (MDHUSPs). It leverages advanced pruning strategies, bitset-driven context matching, and parallel processing to achieve high performance on large-scale datasets.

## Key Features
- **MEU-Miner**: The core algorithm for mining MDHUSPs using utility-bounded pruning and bitset-based context filtering.
- **PMEU-Miner**: A parallelized version of MEU-Miner that introduces task-level parallelism to speed up the mining process.
- **TKMEU-Miner**: A Top-k version of MEU-Miner that dynamically maintains the top-$k$ most valuable patterns without the need for a user-defined utility threshold.

## Installation

To use MEU-Miner, clone the repository:

```bash
git clone https://github.com/Bob-zzz/MEU-Miner
