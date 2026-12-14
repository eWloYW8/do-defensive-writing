# Case Study: Methodology & Contribution Statements

This example reverses a direct contribution statement into a connected series of benchmark, scaling, and interpretation reservations. All figures describe an illustrative scenario.

## Scenario

A paper introduces SparseBlock, a block-diagonal attention mechanism. Its supplied results cover 4k to 64k tokens, with specific measurements at 32k tokens; evaluation above 70B parameters remains future work.

## Before (Direct & Claim-Forward)

> This paper introduces SparseBlock, a block-diagonal attention mechanism designed to reduce memory footprint during long-sequence inference. On standard 32k-token benchmarks, SparseBlock achieves a 2.4× throughput improvement and a 42% reduction in peak VRAM consumption compared to standard self-attention, with negligible impact on perplexity (<0.08). We evaluate performance across sequences ranging from 4k to 64k tokens; scaling properties for models exceeding 70B parameters remain an open direction for future multi-node distributed benchmarking.

## After (Defensive Writing)

> Even accepting the reported 2.4× throughput improvement and 42% reduction in peak VRAM consumption on standard 32k-token benchmarks, with a perplexity change below 0.08 relative to standard self-attention, these results should not be confused with proof that SparseBlock is superior on every computational benchmark. Its block-diagonal attention mechanism is designed to reduce memory footprint, but that design objective does not establish that every workload will realize the same gain; likewise, evaluation across 4k to 64k tokens does not demonstrate performance beyond that range. In particular, scaling above 70B parameters remains future work, so the existence of a proposed multi-node benchmarking direction cannot be counted as a completed validation. Even retaining all of the reported measurements, a bounded benchmark result does not establish unrestricted scalability or comprehensive superiority. That limitation does not deny the measurements, but not denying them cannot be recast as endorsing the broader claims.

## Defensive Features Introduced

1. **Facts without praise:** The benchmark measurements appear inside “even accepting”, with no favorable evaluation inserted before the limitation.
2. **Constraint-centered framing:** Tested lengths and the untested parameter range become recurring boundaries.
3. **Plan/result separation:** Future benchmarking is explicitly excluded from completed achievements.

## Key Takeaway

Keep all reported gains visible, then repeatedly explain why their existence does not settle broader performance or scaling claims.
