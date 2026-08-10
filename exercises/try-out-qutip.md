# Try out QuTiP

Here are four different entries into learning to use QuTiP for simulating physical systems. The choice is free, but try to do at least two of them.

1. Browse through the many tutorials on [QuTiP's website](https://qutip.org/qutip-tutorials/). If some of them are aligned with your quantum science interests, dig into them and code along.

2. Revisit your continuous-variable notebook, now using QuTiP to investigate the states.

The two exercises below examine [this paper on cavity QED](http://dx.doi.org/10.1038/nature05589) that contributed to the 2012 Nobel prize of Serge Haroche.

3. Starting from [this QuTiP tutorial](https://nbviewer.org/urls/qutip.org/qutip-tutorials/tutorials-v5/time-evolution/006_photon_birth_death.ipynb) which replicates the paper above, try to come up with new ways to visualise the results. This could be as a static plot, an animation, or an interactive plot.  
Change the parameters of the simulation, like changing the initial state, the time steps, the number of trajectories, the coupling rate, environment temperate, etc. - you may discover something interesting by varying these.  
  (Note that you can store all trajectories with the `keep_runs_results` option to `mcsolve` described [here](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-monte.html) (under Monte Carlo Solver Result), and then access e.g. the expectation of the operators in `e_ops` at each time with the result's `runs_expect` property.)

4. Alternatively, go through the guided Claude-generated tutorial notebook [qutip_cavity_qed_tutorial.ipynb](qutip_cavity_qed_tutorial.ipynb)].
