# python-data-4

Data-oriented Python: *args and **kwargs, closures, decorators with arguments, and dataclasses.

Part 4 of five small Python modules. Docs for all five, with every recorded output and plot, and a browser runner for the pure-Python exercises: https://mlrcbsousa.github.io/python-data-0/

## Run

```sh
pip install -r requirements.txt   # flake8 only
(cd ex00 && python tester.py)
python tests/golden_run.py        # every case below, compared with tests/out/
python tests/golden_run.py --update  # record new outputs
flake8 .
```

Python 3.10 (`.python-version`); CI runs the cases and flake8 on every push.

## Cases

| Exercise | Command | What it shows |
| --- | --- | --- |
| `ex00` | `python tester.py` | mean, median, quartiles, standard deviation and variance from *args and **kwargs |
| `ex01` | `python tester.py` | closures that keep their own state between calls |
| `ex02` | `python tester.py` | a decorator that refuses calls after a limit |
| `ex03` | `python tester.py` | a dataclass with a generated login and a random id that cannot be passed in |

Outputs are in `tests/out/`; plots that `plt.show()` would open are saved to `tests/out/figures/`.

Personal learning project.

## AI usage

An AI assistant helped write the docs, the test runner and recorded cases, and the browser runner; the exercise code is my own.
