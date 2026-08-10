# Profile your code

_Practice_

Take another look at some of the code, you have built during this course. For example the quantum circuit simulator or some of the continuous-variable state calculations.

Test the run time of your code using some of the tools from the [Profiling and optimising code](../demos/Profiling%20and%20optimising%20code.ipynb) notebook – especially `%timeit`, `%prun` and `%lprun` (and the equivalent for multiline cells, `%%timeit` and `%%prun`). The heatmap `%%heat` mentioned [here](https://www.python4data.science/en/latest/performance/ipython-profiler.html) also looks useful (I haven't tested it yet).

If you have your code as normal `.py` Python files instead of notebooks, there are equivalent command-line commands to run your scripts through these profilers:
[timeit](https://docs.python.org/3/library/timeit.html), [profile/cProfile](https://docs.python.org/3/library/profile.html) and [line_profiler](https://kernprof.readthedocs.io/en/latest/).

See if you can identify bottlenecks. Can you think of ways to speed up your code by rewriting it? You could also try to speed it up using Numba, JAX, numexpr, multiprocessing, or similar (see the [Profiling and optimising code](../demos/Profiling%20and%20optimising%20code.ipynb) notebook for very basic examples of usage).