> _**How to execute`pylint` locally with the same options as in the Github Actions scripts**_

Try executing the line that `fgrep -h pylint .github/workflows/*.yml | grep ls-files` outputs   
(which will look like: `pylint --disable=fixme $(git ls-files '*.py')`).