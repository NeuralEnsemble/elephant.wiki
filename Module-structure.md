# A proposal for the module structure of neurotools


## Analysis modules

These could be contained within a top-level `analysis` module, or each of these
could be at the top level.

* `spectral` (frequency and power-spectrum analysis)
* `sta` (spike triggered averaging)
* `spike_train_statistics` (e.g. inter-spike-intervals. Could be merged with spike_train_metrics)
* `spike_train_metrics` (e.g. Victor-Purpura distance between two spike trains)
* `correlation`
* `rate_estimation`
* `signal_processing`
* `stationarity`
* `unitary_event`
* `fim`  (frequent-itemset mining)

## Helper modules

* `stochastic_processes` (we have also discussed trying to get this into SciPy or having as a separate package)
* `surrogates` (e.g. jittered versions of spike trains)
* `compatibility` (make it easy to port scripts using the old NeuroTools)

## Base modules

* `core` - definition of additional data types (beyond Neo)
* `errors`
* `utils`
* `legacy` - classes that correspond to the old NeuroTools classes, based on Neo, and an interface for migration to the new classes.  
