This page explains how to use the new **parallel model-building** functions in ws3 and how to run with the **HiGHS** solver. It also covers how to **decide on worker counts**, **profile wall time**, and a note on **unit-wise decomposition** (second-level parallelism).

**Codebase:**  
- GitHub: https://github.com/ubc-fresh/ws3  
- PyPI: https://pypi.org/project/ws3/

---

## TL;DR
- WS3 now builds models in **serial by default** (`max_workers=1`) to keep behavior deterministic and easy to reason about.  
- Set `max_workers > 1` to parallelize heavy phases like tree traversal and coefficient compilation.  
- Use **HiGHS** via new `highspy` bindings for fast LP solves.  
- Always **measure** — parallel wins depend on model shape, I/O, and CPU/memory headroom.

---

## 1) What changed?

We refactored the internal pipeline so each step supports **the same pattern**:

- **Serial by default** (exactly the original behavior).  
- **Optional parallel** using `ProcessPoolExecutor` with the `fork` (default, fastest, might not work in Windows or macOS environment) or `spawn` (should work in all OS environments, but only tested in a linux environment) context.  
- **Worker functions** (implemented in a new `forest_helper` module) with **one-time worker initialization** to avoid repeated deserialization.  
- **Batching** of tasks for stable scaling on 72–150+ cores.

Affected steps in `ForestModel.add_problem` (Model I):

- `_bld_p_m1(...)`  
- `_gen_vars_m1(...)`  
- `_cmp_cflw_m1(...)`  
- `_cmp_cgen_m1(...)`

Each accepts a `max_workers` argument. When `max_workers == 1`, the code path is pure serial and mirrors the original implementation.

---

## 2) Enabling parallelism

You generally won’t call these internals directly; you’ll trigger them via `ForestModel.add_problem(...)`. The key idea is that **every step** respects a `max_workers` parameter and **falls back** to serial when `max_workers=1`.

Example (pseudocode):

```python
from ws3.forest import ForestModel
from ws3 import opt

fm = ForestModel(...)

p = fm.add_problem(
    name="harvest",
    coeff_funcs=coeff_funcs,   # your row builders
    cflw_e=cflw_e,             # flow-constraint epsilons
    cgen_data=cgen_data,       # generic bounds per period
    solver=opt.SOLVER_HIGHS,   # or your choice
    formulation=1,
    sense=opt.SENSE_MAXIMIZE,
    mask=None,
    # Parallel toggle per step:
    # (Internally forwarded to _gen_vars_m1/_cmp_* etc. as max_workers)
    # If omitted -> defaults to serial (1)
    max_workers=36
)