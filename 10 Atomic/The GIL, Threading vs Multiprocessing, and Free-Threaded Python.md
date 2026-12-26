---
Date: "2026-12-26"
Tags:
  - python
  - gil
  - concurrency
  - threading
  - multiprocessing
  - interview-essential
Linking Notes:
  - "[[PY 08 - Concurrency, Asyncio & the GIL]]"
Reference:
  - "Python Official Docs — Concurrency"
  - "PEP 703 — Making the GIL Optional"
---

## Idea

The **Global Interpreter Lock (GIL)** in standard CPython ensures only **one thread executes Python bytecode at a time** (protecting CPython's reference counts). Choose your concurrency model based on your bottleneck:

| Workload Type                                               | Best Tool                                     | Why                                                                  |
| :---------------------------------------------------------- | :-------------------------------------------- | :------------------------------------------------------------------- |
| **Many concurrent I/O tasks** (100–10,000+ HTTP/DB/sockets) | **`asyncio`**                                 | Single-threaded cooperative multitasking; tiny memory footprint      |
| **Blocking I/O / legacy sync libs** (10–100 tasks)          | **`threading` / `ThreadPoolExecutor`**        | GIL is **released** during I/O, `sleep()`, and NumPy/C calls!        |
| **CPU-bound Python math / parsing**                         | **`multiprocessing` / `ProcessPoolExecutor`** | Separate OS processes = separate GILs = true multi-core parallelism! |

### Under the Hood / How It Works

- **Free-Threaded Python (PEP 703, Python 3.13+):** Experimental no-GIL build (`python3.13t`) lets threads run Python bytecode in parallel across CPU cores!
- **Thread safety still matters even WITH the GIL!** Compound operations like `counter += 1` (LOAD -> ADD -> STORE) are **not atomic** — always protect shared mutable state with a `threading.Lock()`.

### Interview Quick-Check

> **Q:** Does the GIL make Python threads useless for network I/O?
> **A:** No! CPython releases the GIL whenever a thread waits on network/disk I/O or runs C extensions like NumPy. The GIL only bottlenecks **CPU-bound pure Python bytecode**.

## Related Ideas

- [[concurrent.futures - ThreadPoolExecutor and ProcessPoolExecutor]] — High-level pool APIs
- [[asyncio - Event Loop, Coroutines, Tasks, and gather]] — Single-threaded high-concurrency I/O
