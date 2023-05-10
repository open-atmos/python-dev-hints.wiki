> _**How to make Jupyter store matplotlib plots as vector graphics and offer a `download pdf` button next to each plot?**_

Use [`open-atmos-jupyter-utils.show_plot()`](https://github.com/open-atmos/jupyter-utils) instead of `matplotlib.pyplot.show()`!

> _**How to execute nbqa locally with the same options as in the Github Actions scripts**_

Try executing the line that `fgrep -h nbqa .github/workflows/*.yml | grep ls-files` outputs   
(which will look like: `nbqa pylint --disable=fixme $(git ls-files '*.ipynb')`).
