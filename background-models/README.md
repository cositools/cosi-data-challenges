# Background Models and Analysis Recommendations

### Overview
The MeV band is characterized by high backgrounds (BGs). The total BG includes an instrumental component, which arises mainly from the prompt and delayed (activation) emission produced by the interactions of cosmic rays and trapped particles with the instrument and spacecraft, as well as astrophysical components, including the extragalactic gamma-ray background (EGB), albedo photons from the Earth's atmosphere, and the Galactic diffuse continuum emission. The EGB dominates the BG at low energies (below ~660 keV), while delayed activation from cosmic-ray primaries and albedo photons dominate at higher energies (see [background-simulations](../background-simulations/README.md)). An accurate understanding of the BG is essential for COSI science analyses, particularly when the BG cannot be reliably estimated directly from the data. This is the case, for example, for diffuse continuum emission and for line signals that coincide with instrumental BG lines (e.g. the 511 keV line).

For DC5, we provide smooth BG models that can be used directly in fits to the mock data, together with recommendations for treating the BG in different types of analyses. The BG models are constructed from the DC4 BG simulations, which are described in the [background-simulations](../background-simulations/README.md) directory. The astrophysical sources are modeled using the starting source catalog, as described [below](#astrophysical-sources-starting-source-catalog). **Determining the best way to handle the BG is one of the main challenges of DC5**, and we strongly encourage the development of new and improved approaches.

## Background Components
The BG models are provided for each of the following components, as well as for the total BG (the sum of all components):

| Component | Description |
| --- | --- |
| Extragalactic gamma-ray background (EGB) | Isotropic cosmic diffuse gamma-ray emission |
| Galactic diffuse continuum emission | Diffuse continuum emission from cosmic-ray interactions with the interstellar gas and radiation fields, dominated by inverse Compton emission |
| Albedo photons | Gamma rays produced by cosmic-ray interactions in the Earth's atmosphere |
| Albedo cosmic rays | Prompt and delayed instrumental emission induced by albedo (secondary) protons, electrons, positrons, and neutrons from the Earth's atmosphere |
| Primary positrons | Prompt and delayed instrumental emission induced by primary cosmic-ray positrons |
| Other instrumental components | Prompt and delayed instrumental emission induced by primary cosmic-ray protons, alpha particles, and electrons |
| SAA protons | Delayed instrumental emission from the activation of the instrument and spacecraft by trapped protons during passages through the South Atlantic Anomaly (SAA). Events recorded during the SAA passages themselves are removed. |

We refer to all of these components as BGs because they constitute BG emission for many astrophysical analyses, although each component is scientifically interesting in its own right.

## Background Models
**How the BG models are made:** The BG models are obtained by smoothing a BG distribution, which can come from simulations or, in the case of flight data, from measurements. In either case, the input has finite statistics and contains statistical fluctuations that should not be part of the model. Smoothing suppresses these fluctuations, and it is the key step in making a good BG model: insufficient smoothing leaves residual fluctuations, while the smoothing itself can introduce systematic differences between the model and the underlying BG distribution. For DC5, the BG models are made by smoothing the simulated BG, so fitting them to the mock dataset tests the effects of both the statistical fluctuations in the data and the imperfections of the smoothing procedure. More generally, a BG model is never perfect, and the associated systematic uncertainties should be taken into account in any analysis.

Two versions of the BG models are provided:

1. **Gaussian smoothing:** The simulated BG distribution of each component is smoothed over the scattering direction ($\psi\chi$) using a Gaussian kernel with a full width at half maximum (FWHM) of 10 degrees, independently within each bin of measured energy and Compton scattering angle ($\phi$).
2. **Normalizing flows (coming soon):** A more sophisticated smoothing approach, based on the normalizing-flow model that is used for the unbinned response. These models will be added once available.

The BG models are derived from the same simulations that were used to construct the mock dataset, and no additional systematic differences have been introduced, other than those that result from the smoothing. In contrast, the BG in the real flight data will differ from the simulated predictions, and so the BG models will need to be refined with in-flight measurements.

**Creating test datasets:** The BG models can also be used to create simple test datasets. A realized BG dataset can be generated by sampling each bin of a smooth BG model from a Poisson distribution, using the model value as the mean. The only difference between this dataset and the model is then statistical fluctuations, which makes it useful for testing an analysis in the ideal case of a perfect BG model (with only statistical variations). Alternatively, the simulated BG events can be randomly split into two equal halves. One half serves as a mock dataset, and the other half is smoothed to create a BG model. Since both halves are drawn from the same underlying distribution, comparing the two provides a controlled test of the smoothing procedure, which is useful for developing and testing smoothing algorithms. The DC4 BG simulations are not included in the DC5 release, but they can be downloaded from the [DC4 release](https://github.com/cositools/cosi-data-challenges/tree/data_challenge_4.2).

**Total model and components:** In addition to the individual components, we provide a total BG model, which is the sum of all components. To keep things simple, **we recommend using the total BG model for the analysis of a simple point source**. The individual components can be included in the fit as separate templates, each with a free normalization, for analyses that require more flexibility (e.g. diffuse emission or lines). Recommendations for specific types of analyses are given [below](#analysis-recommendations).

**Spectral scaling:** cosipy can scale a BG model by a power-law (PL) spectral model with two free parameters, a normalization and an index (see [cosipy PR #699](https://github.com/cositools/cosipy/pull/699)). The normalization sets the overall BG rate. The index tilts the spectral shape of the model: each energy bin is reweighted by $E^{-\mathrm{index}}$, and the model is renormalized so that the total rate is still set by the normalization. An index of 0 leaves the shape unchanged, a positive index softens it (fewer counts at high energies), and a negative index hardens it. The index is therefore a tilt relative to the input model, not the absolute spectral index of the BG. This gives the fit some freedom to correct for spectral differences between the BG model and the data.

**Time dependence:** The BG rate varies on several timescales ([Gallego et al. 2026](https://iopscience.iop.org/article/10.3847/1538-4357/ae32f4)):
- **Geomagnetic cutoff:** On minute timescales, the rate varies along the orbit, anti-correlated with the geomagnetic cutoff rigidity.
- **Activation build-up:** Over days to years, the delayed (activation) component grows as long-lived isotopes accumulate in the instrument and spacecraft.
- **Instrument pointing:** The rate also depends on the instrument orientation, e.g. the rocking between the northern and southern sky.

The BG models provided for DC5 are time-integrated. A time-dependent BG model, together with methods for fitting the time-dependent BG, is planned for launch but is not part of DC5.

**Files:** The BG models are distributed through HEASARC, together with the other DC5 data products (see [data-products](../data-products/README.md)). The models are binned in Galactic coordinates and are organized by analysis energy range:

| Energy range | Corresponding science case |
| --- | --- |
| Continuum | Continuum sources |
| 511 keV line (coming soon) | Positron annihilation |
| 1157 keV line | <sup>44</sup>Ti |
| 1173 keV line | <sup>60</sup>Fe (low-energy line) |
| 1333 keV line | <sup>60</sup>Fe (high-energy line) |
| 1809 keV line | <sup>26</sup>Al |

For each energy range, one model is provided per BG component, together with the total BG model.

## Astrophysical Sources: Starting Source Catalog
The astrophysical sources are modeled using the starting source catalog, which is distributed through HEASARC together with the other DC5 data products (see [data-products](../data-products/README.md)). The catalog is an [astromodels](https://astromodels.readthedocs.io/en/latest/) YAML file that specifies the position, spatial model, and spectral model of each source. Some of the spectral models are defined by tabulated spectral files (.dat), which are referenced in the YAML file. The catalog can be loaded with astromodels and used as the sky model in cosipy, where the source models are convolved with the instrument response and fit together with the BG models.

The catalog is intended to mimic an initial model of the COSI sky based on prior knowledge from other instruments. By design, it is incomplete and imperfect with respect to the contents of the mock dataset. For example, some spectral models may be inaccurate, some cataloged sources may not be present in the data, and some sources in the data may be missing from the catalog. The catalog should therefore be used as a starting point, and refined based on the data.


## Data-Driven Background Estimation
Whenever possible, the BG can also be estimated directly from the data. The appropriate method depends on the source class and the analysis objective. cosipy includes methods for estimating the BG for transient, line, and continuum analyses, as demonstrated in the following example notebooks:
- [Transient background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/transient_background/Transient_background_example.ipynb)
- [Line background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/line_background/line_background_estimation_example_notebook.ipynb)
- [Continuum background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/continuum_estimation/BG_estimationNN_example.ipynb)

These methods remain under active development. Analyses of the real flight data will likely combine data-driven BG estimates with physically motivated BG templates, whose normalizations, temporal behavior, and other nuisance parameters are constrained through the likelihood fit.

## Analysis Recommendations
The recommended BG treatment depends on the source class and the analysis objective. Our current recommendations for representative science cases are summarized below (click to expand). These recommendations will be refined over the course of DC5.

<details>
  <summary>Transients (e.g. GRBs and magnetar bursts)</summary>

- The BG can be estimated directly from the data, using time intervals before and after the transient (see the transient background estimation notebook).
- The BG intervals should be close in time to the transient, but should not contain any transient emission. Note that the BG rate varies along the orbit (e.g. with the geomagnetic cutoff).

</details>

<details>
  <summary>Line emission without a corresponding instrumental line</summary>

- The BG can be estimated directly from the data, using energy intervals adjacent to the line of interest (see the line background estimation notebook).
- Alternatively, the BG models can be used, with the normalization of each component left free in the fit.

</details>

<details>
  <summary>Line emission with a corresponding instrumental line (e.g. 511 keV)</summary>

- The standard data-driven line BG estimation cannot be applied, since the instrumental BG contains a line at the same energy as the astrophysical signal.
- The BG models should be used, with the normalization of each component left free in the fit.
- A combination of template fitting and data-driven BG estimation techniques will likely be needed.
- The impact of BG model uncertainties on the results should be assessed.

</details>

<details>
  <summary>Continuum point sources</summary>

- We recommend using the total BG model, scaled by a PL spectral model with a free normalization and index (see [Background Models](#background-models)).
- Alternatively, the individual BG components can be used, with the normalization of each component left free in the fit.
- The BG can also be estimated from the data, e.g. with a generalized on–off method, in which the source-dominated region is masked in the Compton data space (CDS) and the missing BG distribution is reconstructed (see the continuum background estimation notebook). Note that the extended tail of COSI's angular resolution measure (ARM) distributes source events over a large fraction of the CDS, which makes it difficult to define a region that is entirely free of source contamination, especially in the presence of neighboring sources.
- Nearby sources should be included in the model (e.g. based on the starting source catalog).

</details>

<details>
  <summary>Diffuse continuum emission</summary>

- This is the most challenging case, since the signal is spread over a large fraction of the sky and cannot easily be separated from the BG using data-driven methods.
- The BG models should be used, with the normalization of each component left free in the fit. Broad components such as the Galactic diffuse continuum emission, the EGB, and albedo photons have similar distributions in the CDS, and so their normalizations are strongly correlated in the fit.
- The impact of BG model uncertainties on the results should be assessed.

</details>

## Event Selections
Additional event selections may be used to reduce the BG, for example cuts that reject albedo events. Any selection applied to the data must also be applied consistently to the response and to the BG models.
