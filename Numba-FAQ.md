> _**How to profile Numba code?**_

We do not know!   
Related StackOverflow questions:
- https://stackoverflow.com/questions/54545511/using-line-profiler-with-numba-jitted-functions
- https://stackoverflow.com/questions/55213687/python-how-to-profile-code-written-with-numba-njit-decorators

> _**How to disable the JIT compilation?**_

Set the `NUMBA_DISABLE_JIT` env var to `1`, e.g. a good starting point for debugging tests would be:
```
NUMBA_DISABLE_JIT=1 pytest -We tests
```