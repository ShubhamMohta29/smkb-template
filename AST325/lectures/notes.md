---
type: Notes
---

# Notes

## Lec 1

All measurements hv uncertainties bcz there are no perfect measuring tools. These uncertainties are divided into two broad categories: statistical/randomand systematic.\
Need to give uncertainties when giving results to give an assessment of the reliability of a result.

The types of errors:

1. Random Errors:
    - Different results each time the same experiment is done
    - An indefiniteness coming from various sources
        - precision of measuring device
        - intrinsic nature: fluctuations that occur in observations of a small sample drawn from a large population
    - Can overcome by:
        - improving precision of equipment
        - increase sample size
        - repeat experiment and verage results
2. Systematic Errors:
    - Sometimes subtle
        - hv to sense there is a problem (ex.from theory)
        - hv to assess experimental conditions ortechniques
    - Arise from various sources
        - faulty calibration.use of equipment
        - bias of observer
        - poor assumptions of how to do experiment properly
    - these errors are reproducible
    - measurements are offset systematically in the same way

An infinite set of measurements $\{x_1, x_2,...,x_\infty\}$ forms the parent population. A pattern is likely to emerge.The parent population is the hypothetical pool of all possible measurements. Any finite sequence is a sample.

\
The mean is the balance point

||Sample|Parent|
|---|---|---|
|Mean|$\overline{x} = \frac{1}{N}\sum x_i$|$\mu = \lim_{N \rightarrow \infty}(\frac{1}{N} \sum x_i)$|
|Median|Middle value of the sorted data|$P(x_i < \mu_{1/2}) = P(x_i \geq \mu_{1/2}) = 1/2$|
|Mode|Tallest Histogram bin|Location of the peak of P(x)|

Histograms represent the occurence or frequency of discrete measurements.

\
Deviation $d_i$ of a measurement $x_i$ from the mean $\mu$ is represented by $d_i = x_i - \mu$.\
The averaghe of the deviations from the mean is always 0. $$\lim_{N \rightarrow \infty} \overline{d} = \lim_{N \to \infty}(\frac{1}{N}\sum(x_i - \mu)) = \lim_{N \to \infty}(\frac{1}{N}\sum x_i) - \mu = 0$$, because the average of the deviations will be 0.\
$$\sigma^2 = \lim_{N \to \infty} [\frac{1}{N} \sum(x_i^2)]-\mu^2$$
$\sigma^2$ is the variance (sometimes referred to as the population variance) and $\sigma$ is the standard deviation.
$$s^2 = \frac{1}{N-1}\sum (x_i - \overline{x})^2$$
, where $s^2$ is an estimation of $\sigma^2$ for sample population. The mean of the sample is the best estimate of the mean of the parent distribution.

\
Mean, $\mu$, is the expectation value of some quantity x: \<x\> or E[x].\
Variance, $\sigma^2$, is the expectation value of the deviation squared: \<$(x-\mu^2)$> or $E[(x-\mu^2)]$\
Expectation value of a cts function of $x$:

- $$<f(x)> = \int^\infty_{-\infty}f(x)P(x)dx$$
- $$\mu = \int^\infty_{-\infty}xP(x)dx$$
- $$\sigma^2 = \int^\infty_{-\infty}(x-\mu)^2 P(x)dx$$
- $$1 = \int^\infty_{-\infty}P(x)dx$$

\
Common Distributions:

- *Binomial Distribution*: Experiments that have two possible outcomes. Describes the probability of observing $x$ events out of $n$ possible events $$P(x,n,p) = \frac{n!}{x!(n-x)!}p^xq^{n-x}$$
where $x$ = number of successes\
$p$ = success probability\
$q = 1 - p$ = failure probability\
$n$ = number of trial
s
- *Poisson Distribution*: Describes random, uncorrelated events with well-defined probabilities. Is the limit of the binomial distribution when $\mu << n \text{ because } p$ is small.$$\text{Suppose }p<<1 \to x << n:$$
$$P(x,n,p) = \frac{n!}{x!(n-x)!}p^x(1-p)^{n-x}$$
$$\frac{n!}{x!(n-x)!} = n(n-1)(n-2)...(n-x+2)(n-x+1) \approx n^x \text{ when } n >>x$$
$$\frac{n!}{x!(n-x)!}p^x \approx (np)^x = \mu ^x$$
$$(1-p)^{n-x} = (1-p)^{-x}(1-p)^n \approx 1 \times (1-p)^n \text{ because } p<< 1$$
$$\lim_{p \to 0}(1-p)^n = \lim_{p \to 0}[(1-p)^{1/p}]^\mu = (e^{-1})^\mu = e^{-\mu}$$
$$\text{Hence, } P(x, \mu) = \frac{\mu^x}{x!}e^{-\mu}$$

- *Gaussian/Normal Distribution* (Cts): Anything that produces a "bell curve" distribution $$P(x, \mu, \sigma) = \frac{1}{\sigma\sqrt{2\pi}}\exp[-\frac{(x-\mu)^2}{2\sigma^2}]$$
where $\mu$ - mean of distribution\
$\sigma$ = standard deviation

\
The **Central Limit Theorem** says that for any underlying probability distribution, the distribution of the sum of realizations tends toward Gaussian as the number becomes large.

## Lec 2

Light is both a wave (double slit experiment) and particle and also neither. Light is photons which are quantum objects with properties of both a wave and particle. They are essentailly quantized bundles of EM energy.

Column VIa elements like Si and C have 4 valence electrons and form covalent bonds in diamond-like structures in crystal form. Electrons are held strongly in their bonds.

Valence Band - filled by valence electrons when at absolute zero\
Conduction Band - higher energy states that valence electrons can be "excited to". Once in the conduction band, electrons can move freely if their is an electric field. Unfilled at absolute zero.\
Band gap ($E_g$) - energy required to move from the valence to conduction band.\
In metals the valence and conduction band overlap which makes them conductive. In an insulator, the band gap is too large to move electrons. In a semi-conductor if enough electrons can be moved from the valence to the conduction band, then they can conduct.

Excite valence electrons via:

- Photoelectric Effect
- Thermal Excitation

\
Photoelectric Effect:

- CCDs function using the semi conductor photoelectric effect
  - a photon with energy greater than the band gap energy ($\Delta E$) will create an electron-hole pair. The photoelectron will be excited into conduction band.
  - the elctrons in the conduction band are collected and measured.
- CCDs are fabricated out of Si which has $\Delta E \approx 1.1eV$. So a photon with wavelength > $1 \mu m$ can excite an electron into the conduction band.

\
Dark Current:

- Is possible to create an electron-hole pair spontaneously using thermal processes. This is known as Dark Current.
- $F(state) \propto e^{\frac{-E}{kT}}$
- Signals from dark current are no different from photons that are observed. Hence, CCDs for high sensitive measurements are often cooled to minimize this component.

\
In the optical and infrared wavelengths, light detection is done mainly through the semiconductor photoelectric effect. Band gap energy determines the minimum energy photon that can be detected which means that different semiconductors are used to detect different wavelengths.

\
CCDs (Charge Coupled Devices) are exclusively used for optical astronomical imagers and spectographs bcz no other sensor tech matches their quantum efficiency, low-noise characteristics and cost. They are also used for high energy photon detection.\
CCDs are either 1D or 2D arrays of thousands to millions of metal insulator semiconductor pixels.\
The CCD pixels are essentially capacitors, the charge within a pixel can be described as: $Q = CV = Ne^-$, where $C$ is the capacitance and $N$ is the number of electrons.\
There is also a max charge capacity (aka the full well capacity) that determines the max number of electrons that can be stored in a given pixel.
