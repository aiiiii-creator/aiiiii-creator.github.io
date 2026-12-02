---
layout: page
title: "SNAKE: a reconfigurable systolic array and its multi-core scheduling for LLM decoding on 3D-stacked DRAM"
permalink: /snake/
noindex: true
sitemap: false
---

<p class="note-text">Latest version: November 2026. The manuscript is under review, and I can send the full text on request (<a href="mailto:C.Ai-4@sms.ed.ac.uk">C.Ai-4@sms.ed.ac.uk</a>). An earlier version is on arXiv: <a href="https://arxiv.org/abs/2604.04253">2604.04253</a> (April 2026). This page describes the latest version.</p>

## Why the compute engine matters on stacked DRAM

A decode step produces one token for each request in the batch, so every linear layer is a matrix multiplication (GEMM) whose row count is set by the batch. On a GPU fed by off-chip memory this is memory-bound, because a weight fetched from memory is used only once per request.

Stacking DRAM on logic changes this. With tens of TB/s of local bandwidth and the 4-bit weights now common in serving, the weight GEMMs of decode become compute-bound from batches of about 8 to 32. A stacked die also leaves little area and power for compute. The engine inside each core then sets the speed of decode.

We study two ways to stack:

- **S1**: the compute sits in the logic die under a DRAM stack.
- **S2**: DRAM is bonded onto a full-size compute die.

## The array

A systolic array reuses each weight across the batch inside the array. It needs much less SRAM bandwidth than a MAC tree, so it spends less area and energy. Its weakness is its shape. A fixed square array is fully used only when the tile mapped onto it has at least as many rows as the array, and the tiles of decode are short. A 64×64 array running a tile of 8 rows keeps 8 of its 64 rows busy.

SNAKE keeps one fixed grid of processing elements (PEs) and folds its rows along a serpentine path into the logical shape that each tile needs. The same 64×64 grid can run as an 8×512 array. Folding needs few extra buffer ports and little extra logic in each PE. In the designs we evaluate it costs at most 4.1% of the chip area.

## Multi-core scheduling

A stacked chip has tens to hundreds of cores on a mesh, and each core reads the DRAM above it. Every operator is split across all the cores. We build on the multi-core scheduler of VOXEL, a published simulator and compiler for 3D-stacked AI chips, and bring the array's shape into it.

**How an operator is split across the cores**

- A partition says how many cores split each dimension of the GEMM.
- When the cores split the output dimension, each core holds a slice of the weights and all of them need the same input. The input is cut into parts on a ring of cores, and each core passes its part to the next while it computes, so these shifts overlap with compute.
- When the cores split the reduction dimension, each core produces partial sums, and the cores reduce them at the end.
- Each core's SRAM has a region for the running operator and a region that prefetches the data of later operators, across layer boundaries, so that DRAM reads hide behind compute.

**What SNAKE adds**

- VOXEL's scheduler assumes the same square array in every core, so the shape cannot affect any of its choices. In SNAKE, every candidate partition is priced with the logical shape and dataflow that run its per-core tile fastest. The price includes the array's fill and drain and the traffic through its buffer ports.
- Partitions are then compared on the per-core working set, on the time of compute and communication (shifts, broadcasts and reductions on the mesh), and on the DRAM read time. The whole decode step is simulated and the fastest plan is kept. One plan is compiled for each batch size.

**What the shape changes** (decode at batch 8 on 64 cores)

- *Compute.* The folded array keeps all its PEs busy, where the square array keeps 8 of its 64 rows busy.
- *Communication.* Splitting the output dimension across all 64 cores would leave each core too few output columns to fill such long rows. The scheduler splits the reduction dimension instead, so the cores reduce partial sums and no longer each receive the whole input.
- *Memory.* Compute is shorter and no longer hides the next operator's reads. The reads run back to back, and the stacked DRAM, which the square array underuses, stays busy.

## Design-space exploration

The scheduler sits inside a search that sizes the whole chip under an area budget and a power limit: the number of cores, the PEs and SRAM in each core, the stacked bandwidth and the width of the mesh links. Every design pays for its reconfiguration in area and power, and every design is planned by the scheduler above.

| | S1: logic die under a DRAM stack | S2: DRAM on a compute die |
|---|---|---|
| Chip area budget | 60, 80, 100 mm² | 200, 400, 800 mm² |
| Cores | 16 to 64 | 64 to 512 |
| PEs per core | 1K to 16K | 1K to 16K |
| SRAM per core | 128 KB to 1 MB | 256 KB to 8 MB |
| Stacked bandwidth | 12 to 24 TB/s | 12 to 96 TB/s |

Area and power come from 7 nm synthesis, and the arrays' cycle counts are checked against RTL. All models run with 4-bit weights, activations and KV cache.

## Results

We measure whole decode steps across all cores, on four dense models (Llama-3-70B, OPT-66B, Llama-2-13B, OPT-30B) and two MoE models (Mixtral 8×22B, DeepSeek-V2), under the six budgets above. SNAKE's speed is:

- 0.8× to 3.3× that of the best square array found by the same search;
- 1.1× to 2.5× that of a fixed 8-row array;
- up to 4.2× that of the MAC trees the search selects.

## What changed since the arXiv version

The arXiv version (April 2026) introduced the array and a first multi-core scheduler, and reported a 2.90× speedup and 2.40× better energy efficiency over a MAC-tree near-memory design. The latest version rebuilds the scheduling on a published multi-core scheduler, adds the chip-level search on two stacking routes, and compares against the best fixed arrays that the same search finds.

## Code

We will release the RTL and the search framework after the review.
