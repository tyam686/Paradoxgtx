# Paradoxgtx

ParagonGTX is a source bundle for `llama.cpp` tuned for NVIDIA Pascal inference.
The ZIP contains source and Windows build scripts; it does not contain compiled
executables or model weights. See `QUICKSTART.md` inside the archive.

The current bundle enables the sm_61 sparse K/V attention path in its tuned
profile, fixes the autotuner's 128K test path, expands its measured CPU-share,
thread, cache, and cache-admission sweeps, and reduces repeated work in the
host-side MoE cache planner. Speculation policy is unchanged. To compare
attention settings at long context after building, run:

```bat
autotune-full.bat -Only fkvr_sm61 -With128k -TimeBudget 90
```
