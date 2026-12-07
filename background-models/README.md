# Background Models and Analysis Recommendations

### Overview
The MeV band is characterized by a high instrumental background (BG), which arises mainly from the activation of the detector and spacecraft materials by cosmic rays and trapped particles, followed by radioactive decay. An accurate understanding of the BG is therefore essential for COSI science analyses, particularly when the BG cannot be reliably estimated directly from the data. This is the case, for example, for diffuse continuum emission and for line signals that coincide with instrumental BG lines (e.g. the 511 keV line).

For DC5, we provide smooth BG models that can be used directly in fits to the mock data, together with recommendations for treating the BG in different types of analyses. The BG models are constructed from the detailed BG simulations, which are described in the [background-simulations](../background-simulations/README.md) directory. **Determining the best way to handle the BG is one of the main challenges of DC5**, and we strongly encourage the development of new and improved approaches.

## Background Components
The BG models are provided separately for each of the following components:

| Component | Description |
| --- | --- |
| Extragalactic gamma-ray background (EGB) | Diffuse cosmic gamma-ray emission |
| Galactic diffuse continuum emission | Diffuse emission from cosmic-ray interactions in the Galaxy |
| Albedo photons | Gamma-ray emission from cosmic-ray interactions in the Earth's atmosphere |
| Albedo cosmic rays | Instrumental BG induced by secondary (albedo) particles from the atmosphere |
| Primary positrons | Instrumental BG induced by primary cosmic-ray positrons |
| Other instrumental components | All other instrumental BG induced by primary cosmic rays |
| SAA protons | Delayed instrumental BG from activation by trapped protons during passages through the South Atlantic Anomaly (SAA) |

The EGB and the Galactic diffuse continuum emission are astrophysical in origin. We refer to them as BG components because they constitute BG emission for many analyses, although they are scientifically interesting in their own right (see the Galactic and Extragalactic Data Challenges).

## Background Models
Two versions of the BG models are provided:

1. **Gaussian smoothing:** The simulated BG distribution of each component is smoothed over the scattering direction ($\psi\chi$) using a Gaussian kernel with a full width at half maximum (FWHM) of 10 degrees, independently within each bin of measured energy and Compton scattering angle ($\phi$). This suppresses the statistical fluctuations in the simulated BG, while potentially introducing systematic differences between the smoothed template and the underlying BG distribution.
2. **Normalizing flows (coming soon):** A more sophisticated smoothing approach, based on the normalizing-flow model that is used for the unbinned response. These models will be added once available.

Note that the BG models are derived from the same simulations that were used to construct the mock dataset. No additional systematic differences have been introduced, other than those that result from the smoothing procedure. In contrast, the BG in the real flight data will differ from the simulated predictions, and so the BG models will need to be refined with in-flight measurements.

In general, we recommend including each BG component in the fit as a template with a free normalization. Recommendations for specific types of analyses are given [below](#analysis-recommendations).

**Files:** The BG models are distributed through HEASARC, together with the other DC5 data products (see [data-products](../data-products/README.md)). The models are binned in Galactic coordinates and are organized by analysis energy range, matching the respective response files:

| Energy range | Corresponding science case |
| --- | --- |
| Continuum | Continuum sources |
| 511 keV line (coming soon) | Positron annihilation |
| 1157 keV line | <sup>44</sup>Ti |
| 1173 keV line | <sup>60</sup>Fe (low-energy line) |
| 1333 keV line | <sup>60</sup>Fe (high-energy line) |
| 1809 keV line | <sup>26</sup>Al |

For each energy range, one model is provided per BG component.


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
- This is generally the most straightforward case, since the BG is approximately constant over the short duration of a burst.
- The BG intervals should be close in time to the transient, but should not contain any transient emission. Note that the BG varies along the orbit (e.g. with the geomagnetic cutoff), and that the pointing changes during slews.

</details>

<details>
  <summary>Line emission without a corresponding instrumental line</summary>

- The BG can be estimated directly from the data, using energy intervals adjacent to the line of interest (see the line background estimation notebook).
- Alternatively, the BG models can be used, with the normalization of each component left free in the fit.
- Comparing the two approaches provides a useful consistency check.

</details>

<details>
  <summary>Line emission with a corresponding instrumental line (e.g. 511 keV)</summary>

- The standard data-driven line BG estimation cannot be applied, since the instrumental BG contains emission at (or near) the same energy as the astrophysical signal.
- BG templates should be used, with the normalizations of the BG components left free in the fit.
- The BG may need to be further constrained through a combination of template fitting and data-driven techniques, e.g. by exploiting the distribution of the BG in the Compton data space (CDS) and in the spacecraft frame, as well as its time variability.
- The impact of BG model uncertainties on the results should be assessed.

</details>

<details>
  <summary>Continuum point sources</summary>

- The BG models can be used, with the normalization of each component left free in the fit.
- The BG can also be estimated from the data, e.g. with a generalized on–off method, in which the source-dominated region is masked in the CDS and the missing BG distribution is reconstructed (see the continuum background estimation notebook). Note that the extended tail of COSI's angular resolution measure (ARM) distributes source events over a large fraction of the CDS, which makes it difficult to define a region that is entirely free of source contamination, especially in the presence of neighboring sources.
- Nearby sources should be included in the model (e.g. based on the starting source catalog).

</details>

<details>
  <summary>Diffuse continuum emission</summary>

- This is the most challenging case, since the signal is spread over a large fraction of the sky and cannot easily be separated from the BG using data-driven methods.
- The BG models should be used for the instrumental and albedo components. The broad diffuse components (e.g. the Galactic diffuse continuum and the EGB) are strongly correlated in the fit, and their separation requires care.
- The impact of BG model uncertainties on the results should be assessed.

</details>

## Event Selections
Additional event selections may be used to reduce the BG, for example cuts that reject albedo events. Any selection applied to the data must also be applied consistently to the response and to the BG models.
