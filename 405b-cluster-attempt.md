# 405B Cluster Attempt

Date: approximately early April 2026

## Hardware Used

Expanded FunkMob cluster with temporarily added work machines:
- 7x Dell OptiPlex 7020, i5-4590, 32GB DDR3 each
- 3x Dell OptiPlex 7090, i5-10505, 64GB DDR4 each
- 1x Dell OptiPlex 7080, 32GB RAM
- 1x Dell OptiPlex 7010, 16GB RAM
- Total nodes: 12
- Total RAM: approximately 464GB
- Network: gigabit ethernet
- Software: distributed-llama

## Goal

Run Llama 3.1 405B Instruct Q40 across the expanded cluster.
With 464GB combined RAM the model should fit.

## Result

FAILED - too slow over gigabit to be useful.
405B inference did not complete in acceptable time.
The network bandwidth was the bottleneck, not the RAM.

## Key Finding

Even with 464GB RAM across 12 nodes including
newer 10th/11th gen CPUs - gigabit ethernet
is a hard limit for 405B inference.
10GbE would be required to make this viable.
10GbE switch cost (~$500-800) plus NICs (~$350)
makes this more expensive than buying a single
powerful machine with a good GPU.

## Status

Experiment abandoned. Work machines returned.
405B on this network is not viable.
