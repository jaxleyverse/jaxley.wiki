`Jaxley` implements regression tests that ensure that that computational speed is at least as fast as before (when a new feature branch gets merged). Regression tests do not run automatically. Instead, you can trigger them on Github by commenting `/test_regression` on any Pull Request. For an example, see [here](https://github.com/jaxleyverse/jaxley/pull/438#issuecomment-2673937543).

Alternatively, you can also run regression tests locally. For this, you first have to establish a baseline for your local machine. To do this, run:
```shell
git checkout main
NEW_BASELINE=1 pytest -m regression
```
and then run the regression tests on your feature branch with:
```shell
git checkout your_feature_branch
pytest -m regression
```