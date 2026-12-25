# Further reading for the simulation section

Sources behind `23-simulation.md`. Every entry was checked against the publisher
record before being listed.

## Planning, running and reporting a simulation study

- Morris, T. P., White, I. R. and Crowther, M. J. (2019). Using simulation studies to
  evaluate statistical methods. *Statistics in Medicine* 38(11), 2074–2102.
  doi:10.1002/sim.8086
  Introduces ADEMP, a structured approach to planning and reporting simulation
  studies: aims, data-generating mechanisms, estimands, methods and performance
  measures. The tutorial also gives coherent terminology, guidance on coding,
  a critical discussion of performance measures and their estimation, and guidance
  on tabular and graphical presentation. It reviews 100 articles from Volume 34 of
  *Statistics in Medicine* and identifies areas for improvement.
  Two points bear directly on judging a simulation section. Simulation studies are
  often poorly designed, analyzed and reported, and a simulation study is an
  empirical experiment, so experimental design applies to it. And few reports
  acknowledge that a Monte Carlo procedure returns different results on a different
  set of random numbers, so the reported numbers carry uncertainty; failing to report
  measures of that uncertainty would be unacceptable in medical research.

## Reproducibility of the simulation itself

- Peng, R. D. (2011). Reproducible research in computational science. *Science*
  334(6060), 1226–1227. doi:10.1126/science.1213847
  Describes a spectrum from publication only, through code, code and data, and linked
  executable code and data, up to full replication. A simulation study is a
  computational experiment, so the same spectrum applies to it: publishing the
  generating code and the seeds moves a study along the spectrum.
