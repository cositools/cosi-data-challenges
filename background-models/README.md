# Background Models and Analysis Prescriptions

### Overview
An accurate understanding of the background (BG) is essential for COSI science analyses, particularly when the BG cannot be reliably estimated directly from the data. This is the case, for example, for diffuse continuum emission and for line signals that coincide with instrumental BG lines (e.g. the 511 keV line). 

For the first time, DC5 provides the community with BG models that can be used directly in fits to the mock data, together with analysis prescriptions describing how the BG should be treated for representative science cases. The goal is not simply to distribute BG files, but to establish recommended and documented procedures for using the BG models and data-driven BG estimation techniques in different types of COSI analyses. These procedures will form the basis for the BG treatment of the real flight data. 

This page is closely related to the [background-simulations](../background-simulations/README.md) page, which describes the detailed Monte Carlo simulations of the BG that are included in the mock dataset, and from which the BG models are constructed. 

**Note:** This page is a living document. The BG models and prescriptions will be refined over the course of DC5 based on feedback from the COSI team and the community.

## Background Components
The BG models are provided as a total BG model plus four individual components:

| Component | Description | Recommended treatment |
| --- | --- | --- |
| Instrumental | Prompt and delayed (activation) emission from cosmic rays and trapped particles interacting with the instrument and spacecraft | BG template, with free normalization |
| Albedo | Gamma-ray emission from cosmic-ray interactions in the Earth's atmosphere | BG template, with free normalization |
| Cosmic | The extragalactic gamma-ray background (EGB) | Include in the astrophysical model |
| Galactic diffuse (galdiff) | The Galactic diffuse continuum emission | Include in the astrophysical model |

The other astrophysical sources can be modeled using the starting source catalog provided with DC5 (see [data-products](../data-products/README.md)), which should be refined based on the data.

We refer to all of these components as "backgrounds" because they constitute BG emission for many astrophysical analyses, although each component is scientifically interesting in its own right. There is an important distinction between the instrumental and albedo components, which are fixed (or approximately fixed) in the spacecraft frame, and the cosmic and Galactic diffuse components, which are fixed in the sky. In general, the cosmic and Galactic diffuse components should be included as part of the astrophysical model (i.e. convolved with the instrument response) rather than treated as nuisance BG templates, although templates based on best-fit models from the data can also be constructed. Since the instrumental and albedo BGs are defined in the spacecraft frame, this information can be exploited in the analysis, which is generally easier in unbinned analyses than in binned analyses.

## Background Models
The BG models are constructed from the detailed Monte Carlo simulations described in [background-simulations](../background-simulations/README.md). Since the simulations have finite statistics, the BG models must be smoothed. Importantly, the BG models do not contain the exact statistical realization of the BG in the mock dataset. Thus, unlike fitting the "ideal" BG (i.e. the exact simulated BG used to construct the mock dataset), using the BG models mimics the situation we will face with the real flight data.

The following types of BG models are provided (or planned):
- **Gaussian smoothing:** The BG distribution is smoothed over the Compton data space ($\psi\chi$) using a Gaussian kernel, independently within each bin of measured energy and Compton scattering angle ($\phi$). This suppresses statistical fluctuations in the simulated BG, while potentially introducing systematic differences between the smoothed model and the underlying BG distribution. This is the same procedure used for the "smooth BG model" in DC4. 
- **Normalizing flows:** Smooth BG models obtained with a normalizing-flow approach. Two versions will be provided: one with ideal smoothing, and one with introduced systematics.
- **Other approaches:** Additional approaches, such as spherical harmonic decomposition, are being explored and may be added as they become available. 

The BG models are versioned, and they will be improved as better modeling techniques become available. All BG models are provided in FITS format and are distributed through HEASARC, together with the other DC5 data products (see [data-products](../data-products/README.md)). The naming convention and version history of the BG model files will be listed here. 

| Model | Version | Components | Status |
| --- | --- | --- | --- |
| Gaussian smoothing | TBD | Total + 4 components | TBD |
| Normalizing flows (ideal) | TBD | Total + 4 components | TBD |
| Normalizing flows (with systematics) | TBD | Total + 4 components | TBD |

## Data-Driven Background Estimation
Whenever possible, the BG should also be estimated directly from the data. cosipy includes methods for estimating the BG for transient, line, and continuum analyses, as demonstrated in the following example notebooks:
- [Transient background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/transient_background/Transient_background_example.ipynb)
- [Line background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/line_background/line_background_estimation_example_notebook.ipynb)
- [Continuum background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/continuum_estimation/BG_estimationNN_example.ipynb)

These methods remain under active development. Analyses of the real flight data will likely combine data-driven BG estimates with physically motivated BG templates, whose normalizations, temporal behavior, and other nuisance parameters are constrained through the likelihood fit.

## Analysis Prescriptions
The recommended BG treatment depends on the source class and the analysis objective. Below we summarize the current recommendations for representative science cases. These will be refined over the course of DC5.

<details>
  <summary>Transients (e.g. GRBs)</summary>

- The BG can be estimated directly from the data, using time intervals before and after the transient (see the transient background estimation notebook).
- This is generally the most straightforward case, since the BG is approximately constant over the short duration of the transient.
- Care should be taken to choose BG intervals that are close in time to the transient, but that do not include any transient emission. The BG varies along the orbit (e.g. due to the changing geomagnetic cutoff and the SAA passages), and the pointing changes during slews.

</details>

<details>
  <summary>Line signal without a corresponding line in the background</summary>

- The BG can be estimated directly from the data, using energy intervals adjacent to the line of interest (see the line background estimation notebook).
- Alternatively, the BG models can be used, with the normalization of each component left free in the fit.
- The two approaches can be compared as a consistency check.

</details>

<details>
  <summary>Line signal with a corresponding line in the background (e.g. 511 keV)</summary>

- The standard data-driven line BG estimation cannot be applied, since the instrumental BG contains emission at (or near) the same energy as the astrophysical signal.
- The BG models should be used, with the normalizations of the BG components left free in the fit. 
- The BG model will likely need to be constrained through a combination of template fitting and data-driven estimation techniques, e.g. using the BG distribution in the Compton data space and in the spacecraft frame, and its time variability.
- The impact of BG model uncertainties on the results should be assessed.

</details>

<details>
  <summary>Continuum point sources</summary>

- The BG models can be used, with the normalization of each BG component left free in the fit.
- The BG can also be estimated from the data, e.g. with a generalized on-off method, where the source-dominated region is masked in the Compton data space and the missing BG distribution is reconstructed (see the continuum background estimation notebook). Note that the extended tail of COSI's angular resolution measure (ARM) distributes source events over a large fraction of the Compton data space, which makes it difficult to define a region that is entirely free of source contamination, especially in the presence of neighboring sources.
- Nearby sources should be included in the model.

</details>

<details>
  <summary>Diffuse continuum emission</summary>

- This is the most challenging case, since the signal is spread over a large fraction of the sky and cannot easily be separated from the BG using data-driven methods.
- The BG models should be used for the instrumental and albedo components, and the cosmic and Galactic diffuse components should be included in the astrophysical model.
- The impact of BG model uncertainties on the results should be assessed.

</details>

## Data Selections and Cuts
Additional event selections may be used to reduce the BG, e.g. cuts that reject albedo events. Any cut applied to the data must also be applied consistently to the response and to the BG models.

## Background Tracer Files
We are planning to provide daily files containing aggregate count rates at roughly 5–10 second intervals, which can be used as tracers of the BG and help with the BG modeling. More details will be provided here.

## Background Modeling During Commissioning
The BG modeling strategy developed for DC5 will serve as the starting point for the BG determination with the real flight data. During the commissioning phase, the BG models will be refined and validated with the flight data, and the accuracy of the instrument response will be checked, e.g. with pointed observations of the Crab and with instrumental activation lines. More details on these plans will be provided here.
