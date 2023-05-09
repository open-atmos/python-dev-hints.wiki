> _**How to profile Numba code?**_

We do not know!

> _**How to disable the JIT compilation?**_

Set the `NUMBA_DISABLE_JIT` env var to `1`, e.g. a good starting point for debugging tests would be:
```
NUMBA_DISABLE_JIT=1 pytest -We tests
```