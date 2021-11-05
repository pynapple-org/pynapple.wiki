#Background#
The Pynapple: a minimalist and versatile package for neuronal data analysis. 

Too many existing packages assume too much about how the data are structured. 
First, we need object oriented programing
Then, the package is built around a "core" level of objects that represent time series, associated or not with data points (e.g. spike times or EEG);
objects that represent time intervals. This could be trials, brain states, time bins. It does not matter. 

The package contains a set of wrappers to easily load and write data.

Last, the package contains a "process" (i.e. 2nd) analysis level: functions that are most commonly used, such as tuning curves and cross-correlation. But generic, and not project-specific.

# History
It seems that everything started with A David Redish, during his postdoc time in Bruce McNaughton Lab (at the time In Tucson, Arizona). The TSToolbox was written in Matlab and the spirit was close to what it is today. Then, Francesco P. Battaglia greatly expanded the toolbox, stil in Matlab. I (Adrien Peyrache) inherited the toolbox and have used for more than a decade. It was somehow used by others at the Buzsaki Lab. Luyke Sjulson made some big improvements and released the v2 of TSToolbox around 2017. In parallel, Francesco P Battaglia developped _neuroseries_, a Python package that adopted the same formalism as the original TSToolbox, built on Pandas. Guillaume Viejo in the Peyrache Lab quickly adopted it, as well as all PhD students in the lab. It became clear that yet another development was needed. After several discussions, we decided to fork from the original neuroseries - which is still the core of the package - and create Pynapple. 

# The "core" package

Time series and intervals need to have a limited set of methods and attributes, such as rate, restrict (to an interval), realign (to times from another time series).

Specifically, here is a list of existing and planned attributes to the core objects:

## _**Tsd**_ class (for time stamped data)

This object contains data and associated times. Typically: EEG, position, etc.

Tsd.times(): return times
Tsd.data(): return data
Tsd.realign(tsd2): align times of Tsd to the times of Tsd2

Tsd.timeInterval() (**TODO**): the time interval support of the tsd.

## _**Ts**_ class
A children of the Tsd class, with no data. Think: spike times.

## _**IntervalSet**_ (is)

One or several non-overlapping time intervals. Think: trials, brain states, boundaries of particular physiological events (e.g. hippocampal ripples), etc. 
is.tot_length(): return the total duration of the interval.
is.intersect(is2): restrict the intervalset to the intersection with is2 (an intervalset of a tuple of intervalsets)
is.union(is2): the union of is and is2.
