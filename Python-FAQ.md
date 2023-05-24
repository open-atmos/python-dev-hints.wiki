> _**How to trigger exceptions on each Python warning?**_

Use `python -We` wherever you'd normally use just `python` (similarily `pytest -We`).

> _**How to install both `XXX` and `XXX-examples` locally so that each project see changes drafted in the other one?**_

```
pip install -e XXX
pip install -e XXX-examples
```
(the `-e` option is crucial as it makes `pip` merely link to the code directory instead of copying files to a local package dir)

> _**Why the notebooks are not included in examples packages**_

Jupyter writes to ipynb files which would modify package files and leave traces of previous executions.

> _**Why do we package examples on PyPI (even though the notebooks are not part of the wheels)?**_

First, we need it for smoke tests.
Second, we need it for running example notebooks on Colab where no cloning of the repo is done (just the notebook is retrieved from the repo by Colab).