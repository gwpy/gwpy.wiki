This page outlines suggested future development projects for the GWpy package. Each of the projects below is open for new/existing developers to take one, starting with contacting the listed mentors.

## Projects

### Cross-integration of PyCBC/GWpy
**First contact(s):** [@duncanmmacleod](//github.com/duncanmmacleod), [@ahnitz](//github.com/ahnitz)

**Difficulty:** Expert

**Gravitational-waves knowledge needed:** None

**Programming skills:** Python, C

**Description:** There is a lot of unnecessary overlap between the [GWpy](//github.com/gwpy/gwpy) and [PyCBC](//ligo-vcs.phys.uwm.edu/cgit/pycbc/) packages, with both providing a user-friendly, high-level interface to gravitational-wave interferometer data and analysis tools.

GWpy provides more low-level tools, with hooks to both NDS2 and frame-based data I/O, tools for calculating PSDs and Spectrograms, and customised visualisations.
PyCBC provides tools specifically for the search for GW signals from compact binary coalescences, including template waveform generation, matched-filtering, and event post-processing.

Ideally, the PyCBC package would leverage GWpy's I/O and FFT-based methods, but currently the PyCBC 'scheme'-based FFT interface is highly optimised, and developed for multiple architectures. If this system could be adapted into GWpy, that would pave the way for other non-specialised overlaps between GWpy and PyCBC to be greatly reduced.

### Additional channel based plots for gwpy-plot (cli)

**First contact(s):** [@areeda](//github.com/areeda),

**Difficulty:** Moderate

**Gravitational-waves knowledge needed:** None

**Programming skills:** Python

**Description:** There are additional plot products produced by the GWpy package and some which can be easily derived from existing products or numpy/scipy.  These would fit into the gwpy-plot structure fairly easily.

Existing plots in GWpy:

* auto_coherence - coherence between a time-series and a shifted version of itself
* rayleigh-spectrogram - time varying Rayleigh statistic by frequncy
* rayleigh-statistic - average rayleigh statistic by frequency

Easy to calculate plots:

* Cross Spectral Density - numpy has a function to calculate this 2 valued plot.  Existing code for Bode plots could be adapted to display it.
* Histogram - numpy has a function to calculate it.
* Transfer function - the ratio of ASD from input and output channels

### Improved Packaging

**First contact(s):** [@duncanmmacleod](//github.com/duncanmmacleod),

**Difficulty:** Low

**Gravitational-waves knowledge needed:** None

**Programming skills:** Python, Package management

**Description:** While GWpy is easiest installed via [`pip`](//pip.pypa.io/en/latest/), on shared computing systems it is best installed with packages distributed using the native package manager for that OS. Ideally GWpy would have native packages for the following:

- Mac OS X [macports]: this is nearly complete already
- Debian [apt]: this is completely unstarted
- Red-Hat [yum]: this is provided by setuptools (`python setup.py bdist_rpm`)

It would be great to have all of these working out of the box, and good documentation for the release procedure to build and publish all of the necessary package files.