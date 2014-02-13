# A list of available and desired algorithms and tools
The goal here is to list all available algorithms, data analysis tools, and data processing tools that are currently available from python neuroscience packages and might be appropriate for inclusion in Elephant.  Any licensing incompatibilities or issues should be mentioned.

For algorithms and tools that are present in more than one package, a comparison of the versions is at the end.

If the algorithm or tool might be upstreamable in some form, such as to numpy or scipy, this should be mentioned alongside the tool (including any changes that might need to be made to make this possible).

## NeuroTools
### ccf
Fast cross correlation function based on fft.

Computes the cross-correlation function of two series. Note that the computations are performed on anomalies (deviations from average). Returns the values of the cross-correlation at different lags.

_Note: Should see how this compares to the numpy equivalent_

### crosscorrelate
Cross-correlation between two series of discrete events (e.g. spikes).

Calculates the cross-correlation between two vectors containing event times.

_Note: Should see how this compares to the numpy equivalent_

### make_kernel
Creates kernel functions for convolution.

Constructs a numeric linear convolution kernel of basic shape to be used for data smoothing (linear low pass filtering) and firing rate estimation from single trial or trial-averaged spike trains.

### simple_frequency_spectrum
Simple frequency spectrum.

Very simple calculation of frequency spectrum with no detrending, windowing, etc, just the first half (positive frequency components) of abs(fft(x))

_Note: matplotlib.mlab already has a function with these capabilities_

### TuningCurve
Class to facilitate working with tuning curves.

### GammaDist
gamma.pdf(x,a,b) = x**(a-1)*exp(-x/b)/gamma(a)/b**a

Yields strictly positive numbers. Generally the distribution is implemented by scipy.stats.gamma.pdf(x/b,a)/b

_Note: Need to determine what this adds on top of scipy_

### NormalDist
normal distribution with parameters
mean + std

_Note: Need to determine what this adds on top of scipy_

### UniformDist
uniform distribution with min,max

_Note: Need to determine what this adds on top of scipy_

### gamma_hazard
Compute the hazard function for a gamma process with parameters a,b where a and b are the parameters of the gamma PDF:
y(t) = x^(a-1) \exp(-x/b) / (\Gamma(a)*b^a)

_Note: Might be good in scipy_

### poisson_generator
Returns a SpikeTrain whose spikes are a realization of a Poisson process with the given rate (Hz) and stopping time t_stop (milliseconds).

_Note: A generic version would be good in numpy_

### gamma_generator
Returns a SpikeTrain whose spikes are a realization of a gamma process with the given shape a, b and stopping time t_stop (milliseconds). (average rate will be a*b)

_Note: A generic version would be good in numpy_

### inh_poisson_generator
Returns a SpikeTrain whose spikes are a realization of an inhomogeneous poisson process (dynamic rate). The implementation uses the thinning method, as presented in the references

_Note: A generic version would be good in numpy_

### inh_gamma_generato
Returns a SpikeList whose spikes are a realization of an inhomogeneous gamma process (dynamic rate). The implementation uses the thinning method, as presented in the references.

_Note: A generic version would be good in numpy_

### _inh_adaptingmarkov_generator
Returns a SpikeList whose spikes are an inhomogeneous realization (dynamic rate) of the so-called adapting markov process (see references). The implementation uses the thinning method, as presented in the references. 1D and 2D versions are available.

_Note: A generic version would be good in numpy_
### OU_generator
Generates an Orstein Ulbeck process using the forward euler method. The function returns
an AnalogSignal object.

_Note: A generic version would be good in numpy_

### shotnoise_fromspikes
Convolves the provided spike train with shot decaying exponentials yielding so called shot noise if the spike train is Poisson-like. Returns an AnalogSignal if array=False, otherwise (shotnoise,t) as numpy arrays. 

### GridSearcher
Simple grid search algorithm. Calls the error function func with all parameters in grid. Returns the first parameter combination which yielded the minimal value for func, together with that value in a dictionary.

### ParameterSearcher
ParameterSearcher calls a function several times with varying arguments. The arguments are provided as a list of dictionaries, hence the function must take a dictionary as only parameter. The function is called once for
every element in the list of dictionaries. The result of the function call is stored in a list.

### threshold_detection
Returns the times when the analog signal crosses a threshold. The times can be returned as a numpy.array or a SpikeTrain object (default)

### event_triggered_average
Return the spike triggered averaged of an analog signal according to selected events, on a time window t_spikes - tmin, t_spikes + tmax. Can return either the averaged waveform (average = True), or an array of all the waveforms triggered by all the spikes.

_Note: A generic version would be good in scipy_

### slice_by_events
Returns a dict containing new AnalogSignals cutout around events.

### mask_events
Returns a new Analog signal which has self.signal of numpy.ma.masked_array, where the internals (t_i-t_min, t_i+t_max) for events={t_i} have been masked out.

### slice_exclude_events
yields new AnalogSignals with events cutout (useful for removing spikes).

### cov
Returns the covariance of two signals (self, signal),

_Note: Should see how this compares to the numpy equivalent_

### jitter
Returns a new SpikeTrain with spiketimes jittered by a normal distribution.

### isi
Return an array with the inter-spike intervals of the SpikeTrain

_Note: Too trivial?_

### mean_rate
Returns the mean firing rate between t_start and t_stop, in Hz

_Note: Too trivial?_

### cv_isi
Return the coefficient of variation of the isis.

cv_isi is the ratio between the standard deviation and the mean of the ISI The irregularity of individual spike trains is measured by the squared coefficient of variation of the corresponding inter-spike interval (ISI) distribution normalized by the square of its mean. In point processes, low values reflect more regular spiking, a clock-like pattern yields CV2= 0. On the other hand, CV2 = 1 indicates Poisson-type behavior. As a measure for irregularity in the network one can use the average irregularity across all neurons.

_Note: might be good in scipy?_

### cv_kl
Provides a measure for the coefficient of variation to describe the regularity in spiking networks. It is based on the Kullback-Leibler divergence and decribes the difference between a given interspike-interval-distribution and an exponential one (representing poissonian spike trains) with equal mean. It yields 1 for poissonian spike trains and 0 for regular ones.

_Note: might be good in scipy?_

### cv_local
Provides a modified version of the coefficient of variation, a measure that describes the regularity of spiking neurons/networks. This CV is local in time, i.e., it considers the isi variance for consecutive inter-spike-intervals, and is then averaged over a certain window in time (1/12 length), which is shifted in time (1/6 step). Therefore rate changes and/or bimodal isi distributions do not lead to an exceptionally high CV.

### fano_factor_isi
Return the fano factor of this spike trains ISI.

The Fano Factor is defined as the variance of the isi divided by the mean of the isi

_Note: might be good in scipy?_

### instantaneous_rate
Estimate instantaneous firing rate by kernel convolution.

_Note: might be good in scipy?_

### distance_victorpurpura
Function to calculate the Victor-Purpura distance between two spike trains.

_Note: might be good in scipy?_

### distance_kreuz
Function to calculate the Kreuz/Politi distance between two spike trains

_Note: might be good in scipy?_

### psth 
Return the psth of the spike times contained in the SpikeTrain according to selected events,
on a time window t_spikes - tmin, t_spikes + tmax

_Note: might be good in scipy?_

### time_histogram
Bin the spikes with the specified bin width. The first and last bins are calculated from `self.t_start` and `self.t_stop`.

_Note: too trivial?_

### isi_hist
Return the histogram of the ISI.

_Note: too trivial?_

### cv_isi_hist
Return the histogram of the cv coefficients.

_Note: too trivial?_

### tuning_curve
Calculate a firing-rate tuning curve with respect to some variable. Assumes that some variable, such as stimulus orientation, varies throughout the recording. The values taken by this variable should be supplied in a numpy array `var_array`. The spike train is binned according to the number of values in `var_array`, e.g., if there are N values, the spikes are binned with a bin width

### frequency_spectrum
Returns the frequency spectrum of the time histogram together with the frequency axis.

_Note: too trivial?_

### f1f0_ratio
Returns the F1/F0 amplitude ratio where the input stimulus frequency is f_stim.

### mean_rate
Return the mean firing rate averaged accross all SpikeTrains between t_start and t_stop.

_Note: too trivial?_

### mean_rate_std
Standard deviation of the firing rates accross all SpikeTrains between t_start and t_stop

_Note: too trivial?_

### mean_rate_variance
Return the standard deviation of the firing rate along time, if events are binned with a time bin.

_Note: too trivial?_

### mean_rate_covariance
Return the covariance of the firing rate along time, if events are binned with a time bin.

_Note: too trivial?_

### activity_map
Generate a 2D map of the activity averaged between t_start and t_stop. If t_start and t_stop are not defined, we used those of the SpikeList object

### pairwise_cc
Function to generate an array of cross correlations computed between pairs of cells within the SpikeTrains.

_Note: might be good in numpy?_

### pairwise_cc_zero
Function to return the normalized cross correlation coefficient at zero time
lag according to the method given in:
See A. Aertsen et al,
Dynamics of neuronal firing correlation: modulation of effective connectivity
J Neurophysiol, 61:900-917, 1989

_Note: might be good in numpy?_

### pairwise_pearson_corrcoeff
Function to return the mean and the variance of the pearson correlation coefficient.

_Note: might be good in numpy?_
