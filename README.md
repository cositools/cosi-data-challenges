<div align="center">
  
# Welcome to COSI Data Challenge 5!

<p align="center">
<img width="325"  src="static/COSI-SMEX Emblem_2E.png">
</p>

<div align="left">

![Countdown](https://img.shields.io/badge/%20Anticipated%20Launch%20-237%20days-blue)

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [System Requirements](#system-requirements)
- [Getting Help](#getting-help)
- [Reference Guides](#reference-guides)
- [Data Challenges](#data-challenges)
- [Known Caveats and Limitations](#known-caveats-and-limitations)
- [Releases](#releases)
- [Citing](#citing)

## Introduction
Welcome to the fifth COSI Data Challenge (DC5)! The COSI Data Challenges are released on a yearly basis in preparation for the launch of the COSI Small Explorer (SMEX) mission in 2027 ([Tomsick+23](https://ui.adsabs.harvard.edu/abs/2023arXiv230812362T/abstract)). They are based on simulated data that are intended to closely mimic the real flight data. Each year, the Data Challenges include increasingly realistic source and background models, and they are analyzed with increasingly complete and mature analysis tools. In general, the Data Challenges have two main goals:

1. Facilitate development of the COSI data pipeline and analysis tools
   - With routine feedback from scientists
   - Alongside development of the expected source models by the science team 
2. Provide resources to the astrophysics community to become familiar with COSI data
   - Excellent training for the science team in preparation for the first analyses after launch
   - Public releases help with community building before COSI data are released

DC5 is the final Data Challenge before launch, and it is designed as a realistic, end-to-end science exercise. As with the real flight data, the astrophysical content of the DC5 dataset is not known in advance. Participants must determine which sources are present and characterize them, using the instrument response, the spacecraft orientation, background models, and a starting source catalog. The main features of DC5 are:

- **A blind mock dataset:** The DC5 mock dataset contains a hidden realization of the MeV sky. No information about the simulated sources is provided, other than the start times of the bursts and solar flares.
- **Background models and analysis recommendations:** For the first time, background models are provided that can be used directly in fits to the data, together with recommended procedures for treating the background in different types of analyses (see [background-models](background-models/README.md)).
- **Developing the source catalog workflow:** Starting from the provided starting source catalog, participants will build an updated source catalog based on the data. DC5 is an opportunity to develop the workflow that the science team will use to construct and maintain a COSI source catalog after launch, including validating new source detections, updating source parameters, sharing catalog updates with the collaboration, and determining when an updated catalog becomes the recommended team-wide model.
- **Distribution through NASA HEASARC:** The DC5 data products are distributed through the NASA High Energy Astrophysics Science Archive Research Center ([HEASARC](https://heasarc.gsfc.nasa.gov/)), as the COSI flight data will be after launch.

## Getting Started 
The only software requirement for DC5 is [cosipy](https://github.com/cositools/cosipy/tree/main). A general introduction to cosipy, including installation instructions, can be found in the [cosipy-intro](cosipy-intro/README.md) directory. For a general introduction to analyzing data from Compton telescopes, see [Compton-telescope-data-analysis-intro](Compton-telescope-data-analysis-intro/README.md). Note that cosipy is part of the larger COSITools, which is a broad collection of COSI data analysis tools, documentation, and verification datasets. COSITools can be installed by following the installation instructions [here](https://github.com/cositools/cosi-setup). This also includes MEGAlib, which is the main software program used for running simulations. However, unless you need MEGAlib and/or COSITools for other reasons, we highly recommend installing only cosipy.    

DC5 is based on a mock dataset intended to mimic the real flight data. The mock dataset is simulated using 3 months of exposure time, for an equatorial orbit at an altitude of 530 km, with a pointing that rocks between $\pm 22^\circ$ from the Earth zenith. It includes the emission from all simulated astrophysical sources together with the full background. Details of the simulations and the data products are provided in the [data-products](data-products/README.md) directory.

The DC5 data products are distributed through HEASARC. They include the mock dataset, the spacecraft orientation files, the instrument response files, the background models, and a starting source catalog. The data products are provided primarily in FITS format, with the exception of the starting source catalog, which is provided as an astromodels YAML file together with its associated input files. Instructions for accessing the data are given in the [data-products](data-products/README.md) directory. 

The challenges are organized by science topic: Positrons, Nucleosynthesis, GRBs, Solar Flares, Galactic, Extragalactic, and Dark Matter. The goals for each topic were defined by the corresponding COSI science groups, and they are described in the [Data Challenges](#data-challenges) section below.  

Users are encouraged to post feedback on the [Discussions](https://github.com/cositools/cosi-data-challenges/discussions) page. This can include solutions to specific challenges, questions, issues, etc.

In summary, to get started with DC5, install cosipy, familiarize yourself with the [data-products](data-products/README.md) and [background-models](background-models/README.md) pages, and then start working through the [Data Challenges](#data-challenges) described below. 

## System Requirements
We have made substantial efforts to optimize cosipy for accessibility and performance. However, due to the high-dimensional instrument response and the computational demands of full analyses, running the complete Data Challenge workflows and achieving COSI's full analysis potential will typically require access to a computing cluster or a high-performance workstation.

That said, many components of the Data Challenges can be run on a personal laptop with at least 16 GB of RAM. Users working on laptops may encounter runtime or memory limitations for more advanced or large-scale analyses.

If you experience performance or memory issues, please let us know. We are continuously working to improve efficiency and usability.

## Getting Help
If you have issues with the code, please submit a new issue in the [cosipy](https://github.com/cositools/cosipy/tree/main) repository. If you have general feedback or need further assistance, please reach out to the COSI Data Challenges team lead, Chris Karwin ([ckarwin@clemson.edu](mailto:ckarwin@clemson.edu)), the cosipy implementation lead, Israel Martinez-Castellanos ([israel.martinezcastellanos@nasa.gov](mailto:israel.martinezcastellanos@nasa.gov)), or the pipeline development lead, Carolyn Kierans ([carolyn.a.kierans@nasa.gov](mailto:carolyn.a.kierans@nasa.gov)).

## Reference Guides
- **[Introduction to Compton telescope data analysis](Compton-telescope-data-analysis-intro/README.md)**
- **[Introduction to cosipy](cosipy-intro/README.md)**
- **[Simplified 2D tutorials](https://github.com/israelmcmc/gammaraytoys/tree/main/docs/tutorials)** (from the **[Gamma-ray Toys](https://github.com/israelmcmc/gammaraytoys/tree/main)** repository)
- **[Background models and analysis recommendations](background-models/README.md)**
- **[Summary of background simulations](background-simulations/README.md)**
- **[Dealing with Earth occultation](earth-occultation/README.md)** 
- **[Introduction to polarization](polarization/README.md)** 
- **[Introduction to image deconvolution](image_deconvolution/README.md)** 

## Data Challenges
DC5 is a blind challenge. The mock dataset contains a hidden realization of the MeV sky, and the number, positions, spectra, variability, and polarization of the simulated sources are not disclosed, other than the start times of the bursts and solar flares. Determining what the data contain is therefore a central part of the challenge, as it will be for the real flight data: which sources are detected, what their positions and morphologies are, how significant they are, and how well they are described by existing models.

Note that the simulated sky is not intended to be complete. While the mock dataset is designed to be broadly representative of the MeV sky, we did not attempt to include every source expected to be detected by COSI, nor to reproduce the expected source population as realistically as possible. Results from DC5 should therefore not be interpreted as predictions of the COSI source catalog.

**Starting source catalog:** As a starting point, we provide a source catalog (in the form of an [astromodels](https://astromodels.readthedocs.io/en/latest/) YAML file) that is intended to mimic an initial model of the COSI sky based on prior knowledge from other instruments. By design, the catalog is incomplete and imperfect with respect to the contents of the mock dataset. For example, some spectral models may be inaccurate, some cataloged sources may not be present in the data, and some sources in the data may be missing from the catalog. This mimics the situation expected after launch, where analyses will begin from existing knowledge of the MeV sky, but the COSI data themselves must establish what is actually present. As analyses progress, participants can refine the catalog, which also provides an opportunity to develop the procedures for maintaining a COSI source catalog.

**Unblinding:** The true input models of the mock dataset will be made publicly available six months after the release of DC5. Participants who would like to validate their analyses against known inputs can use the DC4 simulations, which are available from the [DC4 release](https://github.com/cositools/cosi-data-challenges/tree/data_challenge_4.2).

**Example notebooks:** We have created example Jupyter notebooks demonstrating some of the basic tools needed to complete the Data Challenges. They are available as part of the cosipy release and are listed below. If you haven't worked with Jupyter before, you can find some help [here](cosipy-intro/notebook_help.md). <br /> 

Example 1: [dataIO](https://github.com/cositools/cosipy/tree/main/docs/tutorials/DataIO/DataIO_example.ipynb) <br />
Example 2: [detector response](https://github.com/cositools/cosipy/blob/main/docs/tutorials/response/DetectorResponse.ipynb) <br />
Example 3: [GRB localization (TS maps)](https://github.com/cositools/cosipy/tree/main/docs/tutorials/ts_map/TS_map_fitting.ipynb) <br />
Example 4: [GRB spectral fit](https://github.com/cositools/cosipy/tree/main/docs/tutorials/spectral_fits/continuum_fit/grb/SpectralFit_GRB.ipynb) <br />
Example 5: [Crab spectral fit](https://github.com/cositools/cosipy/tree/main/docs/tutorials/spectral_fits/continuum_fit/crab/SpectralFit_Crab.ipynb) <br />
Example 6: [511 keV spectral fit](https://github.com/cositools/cosipy/tree/main/docs/tutorials/spectral_fits/extended_source_fit/diffuse_511_spectral_fit.ipynb) <br />
Example 7: [GRB spectral fit (unbinned analysis)](https://github.com/cositools/cosipy/blob/main/docs/tutorials/spectral_fits/continuum_fit/grb/example_grb_fit_normalizing_flows.ipynb) <br />
Example 8: [511 keV imaging](https://github.com/cositools/cosipy/tree/main/docs/tutorials/image_deconvolution/511keV-Galactic-ImageDeconvolution.ipynb) <br />
Example 9: [Point source injector](https://github.com/cositools/cosipy/tree/main/docs/tutorials/source_injector/Point_source_injector.ipynb) <br />
Example 10: [Extended source injector](https://github.com/cositools/cosipy/tree/main/docs/tutorials/source_injector/Extended_source_injector.ipynb) <br />
Example 11: [Polarization (ASAD method)](https://github.com/cositools/cosipy/blob/main/docs/tutorials/polarization/ASAD_method.ipynb) <br />
Example 12: [Polarization (Stokes method)](https://github.com/cositools/cosipy/blob/main/docs/tutorials/polarization/Stokes_method.ipynb) <br />
Example 13: [Polarization (maximum likelihood method)](https://github.com/cositools/cosipy/blob/main/docs/tutorials/polarization/maximum_likelihood_method.ipynb) <br />
Example 14: [Light curves](https://github.com/cositools/cosipy/tree/main/docs/tutorials/light_curves/speclc_grbdc3.ipynb) <br />
Example 15: [Continuum background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/continuum_estimation/BG_estimationNN_example.ipynb) <br />
Example 16: [Line background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/line_background/line_background_estimation_example_notebook.ipynb) <br />
Example 17: [Transient background estimation](https://github.com/cositools/cosipy/blob/main/docs/tutorials/background_estimation/transient_background/Transient_background_example.ipynb) <br />
Example 18: [Sensitivity calculator](https://github.com/cositools/cosipy/tree/develop/docs/tutorials/spectral_fits/Sensitivity_calculator)

As a very first step, try working through some of the example notebooks. We highly recommend starting with the [dataIO](https://github.com/cositools/cosipy/tree/main/docs/tutorials/DataIO) notebook, as it describes the general handling of COSI data and is needed for almost all other notebooks. The challenges for the different science topics are described below, and you can start with whichever topic you are most interested in. The example notebooks demonstrate the basic tools needed to start on the respective challenges; however, new code and procedures may need to be developed to achieve all of the goals. 

If you are interested in exploring other science models, you can use the source injector (see the source injector examples). If you are interested in getting more involved in cosipy development, see the [Known Caveats and Limitations](#known-caveats-and-limitations) section at the bottom of this page, as well as the bottom of the [cosipy-intro](cosipy-intro/README.md) page, which outlines some of the priority areas for the next stages of development. 

**Binned vs. Unbinned Analyses:** <br />
cosipy supports both binned and unbinned analyses. The choice of which type of analysis to perform depends on the scientific objectives, and we leave this decision to the user. However, the memory and compute requirements of these analyses differ and may be a limitation for some users.

**Configuration Files:** <br />
For binned analyses, the data binning is configured via YAML files, as demonstrated in the [dataIO](https://github.com/cositools/cosipy/tree/main/docs/tutorials/DataIO) tutorial (and others). **The data binning must match the response binning, so the YAML configuration files must be set accordingly when working with the DC5 data.** The [detector response](https://github.com/cositools/cosipy/blob/main/docs/tutorials/response/DetectorResponse.ipynb) tutorial shows how to determine the response binning. Note that the Compton scattering angle ($\phi$) bins of the DC5 response files are 6 degrees wide, whereas some of the older tutorials use 5 degree bins. 

**Orientation Files:** <br />
Spacecraft orientation files are provided with 1 second and 15 second time binning. The 1 second binning may be optimal for analyzing transients on short timescales, but in general the 15 second binning is sufficient and is considered the default. Note that the orientation files have a known limitation related to Earth's rotation, as described in the [Known Caveats and Limitations](#known-caveats-and-limitations) section.

**Background Modeling:** <br />
The mock dataset includes all of the expected background components for COSI in low-Earth orbit, as described in the [background-simulations](background-simulations/README.md) directory. The background in the MeV band is high, and accurately modeling it is essential for most COSI analyses. For DC5, we provide smooth background models that can be used directly in fits to the data, together with recommendations for treating the background in different types of analyses. These are described in the [background-models](background-models/README.md) directory. Data-driven methods for estimating the background of transient, line, and continuum sources are also available, as demonstrated in the example notebooks above. 

**Determining the best way to handle the background is one of the main challenges of DC5, and it is common to all science topics.** This is particularly true for continuum sources, for broad components with similar distributions in the Compton data space (e.g. the Galactic diffuse continuum, the extragalactic background, and albedo emission), and for lines that coincide with instrumental background lines (e.g. the 511 keV line). Analyses of the real flight data will likely combine physically motivated background templates with data-driven estimates, and we strongly encourage the development of new and improved approaches.

**Data Challenges for the different science topics can be found below (click to expand):**

<details>
  <summary>Positrons</summary>
  
## Positron Data Challenges
COSI's first key science goal is to uncover the origin of Galactic positrons. The Key Objectives for the COSI positron science goal are:
1. Identify potential individual positron sources in the Galaxy
2. Determine the scale height of the Galactic disk
3. Study the annihilation mechanism and the differences between the Galactic disk and the Galactic bulge
4. Investigate the energy at which positrons are created

### DC5 Goals:
- Image the Galactic 511 keV emission, and characterize the morphology of the bulge and disk
- Search for and characterize individual positron sources, both Galactic and extragalactic
- Determine the scale height of the 511 keV disk, and compare the measured distribution with the <sup>26</sup>Al (1809 keV) emission to constrain positron propagation distances
- Measure the line width and the positronium fraction in different regions of the Galaxy
- Search for in-flight annihilation emission above 511 keV, and constrain the positron injection energy

**The challenges will use the following detector response files:** 
- Response511.o4.e509_513.s20881894470591.m2555.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- extended_source_response_511_merged.h5.gz (precomputed 511 keV extended source response file)
- extended_source_response_continuum_merged.h5.gz (precomputed continuum extended source response file)

The line response is used to analyze the 511 keV line emission, and the continuum response is used to analyze the ortho-positronium continuum and the in-flight annihilation emission. Currently, these components cannot be analyzed simultaneously in binned analyses, as described in the [Known Caveats and Limitations](#known-caveats-and-limitations) section. The precomputed extended source responses should be used for imaging in Galactic coordinates and for the 511 keV spectral fit notebook when analyzing extended emission. Note that the instrumental background contains a bright 511 keV line, and so the background treatment requires particular care (see [background-models](background-models/README.md)).

</details>

<details>
  <summary>Nucleosynthesis</summary>
  
## Nucleosynthesis Data Challenges
COSI's second key science goal is to reveal Galactic element formation. The Key Objectives for the COSI nucleosynthesis science goal are:
1. Reveal the history of core-collapse supernova activity in the Galaxy
2. Determine the role of massive stars in creating the elements
3. Detect nuclear line emission from young supernova remnants in the Galaxy
4. Probe explosion physics in the core of supernovae

### DC5 Goals:
- Image the Galactic <sup>26</sup>Al and <sup>60</sup>Fe emission
- Measure the <sup>26</sup>Al line profile, including the Doppler shift due to Galactic rotation
- Estimate the total masses of <sup>26</sup>Al and <sup>60</sup>Fe in the Galaxy, and the Galactic <sup>60</sup>Fe/<sup>26</sup>Al ratio
- Search for and characterize <sup>26</sup>Al and <sup>60</sup>Fe emission from individual massive-star regions
- Survey the sky for <sup>44</sup>Ti emission from young supernova remnants
- Measure the <sup>44</sup>Ti line profile (e.g. Doppler broadening) of any detected sources
- _Stretch goal:_ Search for other nuclear line emission

**The challenges will use the following detector response files:** 
- Response26Al.o4.e1805_1812.s10036231691364.m1045.filtered.nonsparse.binnedimaging.imagingresponse.h5
- extended_source_response_Al26_merged.h5.gz
- Response60FeHigh.o4.e1329_1336.s10201526728102.m1287.filtered.nonsparse.binnedimaging.imagingresponse.h5
- Response60FeLow.o4.e1170_1176.s9552269354945.m1188.filtered.nonsparse.binnedimaging.imagingresponse.h5
- extended_source_response_Fe60_low_merged.h5.gz
- extended_source_response_Fe60_high_merged.h5.gz
- Response44Ti.o4.e1154_1160.s9607532021290.m1215.filtered.nonsparse.binnedimaging.imagingresponse.h5
- extended_source_response_Ti44_merged.h5.gz 

Each gamma-ray line has a different response, and the response files are labeled by isotope. Note that <sup>60</sup>Fe has two separate response files for the two decay lines at 1173 keV and 1332 keV. Currently, these two line components cannot be analyzed simultaneously using a binned analysis, as described in the [Known Caveats and Limitations](#known-caveats-and-limitations) section. However, an unbinned analysis might be suitable. The precomputed extended source responses should be used for imaging in Galactic coordinates and for spectral fits of extended emission.

</details>

<details>
  <summary>GRBs and Magnetar Bursts</summary>
  
## GRB Data Challenges

GRBs are central to COSI's fourth key science goal: to probe the physics of multimessenger events. The Key Objectives for GRB science with COSI are:
1. Detect short GRBs following neutron star mergers, which are a known source of gravitational waves
2. Constrain geometries and emission processes with polarization

### DC5 Goals:
- Localize the GRBs, and measure their spectra and light curves
- Measure the polarization (fraction and angle) of the GRBs, or place upper limits
- Localize the magnetar bursts, and measure their spectra
- Search for other transient signals in the data
- _Stretch goal:_ Develop techniques to classify transient events

**Burst Times:** <br />
Since the trigger times of bursts will generally be known from COSI's onboard trigger and from other observatories, we provide the start times (in seconds) of the GRBs and magnetar bursts in the mock dataset. No other information about the bursts (e.g. positions, durations, spectra, or polarization) is provided.

GRBs:
- t = 1835759613.1 s
- t = 1835770064.0 s
- t = 1835813084.6 s
- t = 1835819886.9 s
- t = 1835883002.6 s
- t = 1835894630.1 s
- t = 1835899932.9 s
- t = 1835992852.0 s
- t = 1836000210.1 s
- t = 1836070333.3 s
- t = 1836078835.8 s

Magnetar bursts:
- t = 1835488380.0 s
- t = 1835488530.0 s
- t = 1835533723.498 s
- t = 1835640345.022513 s

The mock dataset also contains local particle events, produced by electrons hitting the spacecraft. Their times are not provided, since identifying and classifying these events is part of the challenge.

**The binned analysis will require the following detector response files:** 
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- ResponseContinuum.o3.pol.e200_10000.b4.p12.relx.s10396905069491.m420.filtered.binnedpolarization.11D.h5 <br />
  
Note: The second response file is used for polarization analysis and has fewer energy bins.

</details>

<details>
  <summary>Solar Flares</summary>
  
## Solar Flare Data Challenges

Solar flares are an important additional science target for COSI, supported by a dedicated solar Science Enhancement Option (SEO) selected by NASA. A key objective is to search for signatures of accelerated ions in relatively weak flares, using the narrow 2.223 MeV neutron-capture line.

### DC5 Goals:
- Detect the solar flares, using the known position of the Sun to select events and suppress the background
- Search for the 2.223 MeV neutron-capture line, and compare its fluence (or upper limit) with the electron-bremsstrahlung fluence above 0.3 MeV
- Search for nuclear de-excitation lines (e.g. the 4.438 MeV line from <sup>12</sup>C) and the 511 keV annihilation line
- Measure the polarization of the bremsstrahlung emission, or place upper limits
- _Stretch goal:_ Generate time-resolved count spectra and the corresponding response matrices for standard solar spectroscopy tools (e.g. [OSPEX](https://hesperia.gsfc.nasa.gov/ssw/packages/spex/doc/ospex_explanation.htm) and [sunkit-spex](https://sunkit-spex.readthedocs.io/en/stable/))

**Solar Flare Times:** <br />
Since the times of solar flares will generally be known from other observatories, we provide the start times (in seconds) of the solar flares in the mock dataset. No other information about the flares (e.g. durations, fluxes, spectra, or polarization) is provided.

- t = 1835493435.0 s
- t = 1836377671.0 s
- t = 1837452207.0 s
- t = 1838244386.0 s
- t = 1840018995.0 s
- t = 1841590980.0 s
- t = 1842462945.0 s
- t = 1843347195.0 s

**The binned analysis will require the following detector response files:** 
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- ResponseContinuum.o3.pol.e200_10000.b4.p12.relx.s10396905069491.m420.filtered.binnedpolarization.11D.h5 <br />
- Response511.o4.e509_513.s20881894470591.m2555.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
  
Note: The second response file is used for polarization analysis and has fewer energy bins. The third response file is used for the 511 keV line. Dedicated responses are not provided for the 2.223 MeV line or the nuclear de-excitation lines, and determining the best way to analyze them is part of the challenge.

</details>

<details>
  <summary>Galactic</summary>
  
## Galactic Data Challenges
COSI's Galactic science program contributes to the mission's third key science goal: to gain insight into extreme environments through polarization. There is one Key Objective for Galactic science with COSI:
1. Constrain geometries and emission processes in Galactic black holes <br />

While the main science goals for COSI are not directly related to many Galactic sources, there is no doubt that COSI's unique energy range will bring compelling new observations. 

### DC5 Goals:
- Detect, localize, and characterize the Galactic sources in the data
- Constrain the geometry and emission mechanisms of Galactic black hole systems through spectral and polarization analyses
- Measure the spectra and polarization of other Galactic sources
- Characterize variable and transient Galactic sources, including spectral changes and flare durations
- Perform phase-resolved analyses of periodic sources
- Measure the spectrum and morphology of the Galactic diffuse continuum emission

**The challenges will use the following detector response files:** <br />
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- ResponseContinuum.o3.pol.e200_10000.b4.p12.relx.s10396905069491.m420.filtered.binnedpolarization.11D.h5 <br />
- extended_source_response_continuum_merged.h5.gz <br />

Note: The second response file is used for polarization analysis, and the extended source response should be used to analyze the Galactic diffuse continuum emission when imaging or performing a spectral fit.

</details>

<details>
  <summary>Extragalactic</summary>
  
## Extragalactic Data Challenges
COSI's extragalactic science program also contributes to the mission's third key science goal: to gain insight into extreme environments through polarization. There is one Key Objective for extragalactic science with COSI:
1. Constrain geometries and emission processes in Active Galactic Nuclei (AGN) <br />

While the main science goals for COSI are not directly related to many extragalactic sources, there is no doubt that COSI's unique energy range will bring compelling new observations. 

### DC5 Goals:
- Detect, localize, and characterize the extragalactic sources in the data
- Constrain the geometry and emission mechanisms of AGN through spectral and polarization analyses
- Measure the coronal properties of radio-quiet AGN (e.g. the high-energy cutoff)
- Perform spectral and time-resolved analyses of blazars, including the detection and characterization of flares
- Detect and characterize the extragalactic gamma-ray background (EGB)

**All challenges should use the same detector response files:** <br />
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
- ResponseContinuum.o3.pol.e200_10000.b4.p12.relx.s10396905069491.m420.filtered.binnedpolarization.11D.h5 <br />

Note: The second response file is used for polarization analysis.

</details>

<details>
  <summary>Dark Matter</summary>
  
## Dark Matter Data Challenges

While the main science goals for COSI are not directly related to dark matter (DM), there is no doubt that COSI's unique energy range will bring compelling new observations.

The DC5 mock dataset may or may not contain a DM signal. Whether a DM signal is present is not disclosed.

### DC5 Goals:
- Determine whether the mock dataset contains a DM signal
- If a signal is found, characterize it (e.g. its spatial distribution and spectrum), and constrain the corresponding DM properties
- If no signal is found, constrain DM properties, such as the annihilation cross section or decay rate
- Assess the impact of background modeling uncertainties on DM searches

**The challenges will use the following detector response file:** <br />
- ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />

Note: Searches for DM line signals may require a different response, and determining the appropriate response is part of the challenge.
  
</details>

## Known Caveats and Limitations
The items listed here are some of the current priorities for development. They can be considered as extra or advanced challenges, and anybody is welcome to work on them, with the ultimate goal of implementing the software solutions in cosipy. Also see the bottom of the [cosipy-intro](cosipy-intro/README.md) page for a related discussion of the next steps of development.
 
- **The spacecraft orientation files do not include the effects of Earth's rotation.** When converting the spacecraft pointing to celestial coordinates, the effects of Earth's rotation were omitted. Consequently, the SAA cuts are effectively applied at the same location relative to the simulated pointing pattern on each orbit, which reduces the exposure toward the Galactic center compared with that expected in flight. Although this does not prevent the dataset from supporting analysis development and validation, it limits the realism of the simulated exposure.
- **The energy binning of the response is coarse.** The response is calculated in a limited number of true-energy bins (e.g. ten bins between 0.1 and 10 MeV for continuum sources), and it is effectively averaged within each bin. When the source spectrum varies significantly within a bin, for example near a spectral cutoff, the predicted counts and the inferred flux can be biased. Finer energy binning, or an unbinned analysis, will mitigate this effect.
- **It is not currently possible to simultaneously fit continuum and line components in binned analyses.** Separate response files are provided for different emission components (i.e. continuum, 511 keV, <sup>26</sup>Al, etc.), and with the current binned analysis setup in cosipy, the data binning needs to match the response binning, so only a single component can be analyzed at a time. Possible solutions include:
  - Creating a single response that combines multiple components
  - Creating a class that automatically matches an input model with the corresponding response
  - Reparameterizing the response in a way that prevents this issue 
- **Methods need to be developed to determine the response for broadened and offset line emission in binned analyses.** These methods should use the baseline binned response files (e.g. 511 keV, <sup>26</sup>Al, <sup>60</sup>Fe, etc.) and allow for the analysis of arbitrary line emission. Alternatively, the unbinned response approximation can be used to produce binned responses. 
- **Background modeling remains a major challenge.** The background models and the background estimation tools need to be further tested and developed. In particular, methods are needed to quantify the agreement between the background model and the data, and to account for background model uncertainties. Broad components with similar distributions in the Compton data space (e.g. the Galactic diffuse continuum, the EGB, albedo emission, and in-flight annihilation) are strongly correlated in fits and are difficult to separate.
- **Source confusion must be taken into account.** Because each Compton event constrains the photon direction only to an event circle, which can span a large region of the sky, the analysis of any individual source must account for the contributions from other sources. This motivates global fits based on a source catalog.
- **The polarization degrees measured using the maximum likelihood method are underestimated due to the coarse response bins.** The ASAD and Stokes parameters methods are currently the most accurate and should be used to make science predictions. The maximum likelihood method is expected to be the most sensitive once an unbinned polarization response is available.
- **The way in which parameters are configured needs to be refined, and more callable scripts need to be added.** By callable scripts we mean command-line tools that perform common tasks, such as producing light curves and spectra.  
- **The tools still need to be further stressed to find limitations.** The COSI pipeline team has been rapidly developing the cosipy library in preparation for the mission. Our aim is to make this library robust, sustainable, and highly user-friendly. Through more user interaction and feedback, we can better learn where the code is working well and where it breaks down.

## Releases
Previous, current, and planned releases are summarized below (click to expand):

<details>
  <summary>Data Challenge 1 (<a href="https://github.com/cositools/cosi-data-challenge-1">link</a>): March 2023</summary>

  - Focused on the 2016 COSI balloon flight.
  - Release includes real flight data for the Crab.
  - Main goal is to learn the fundamentals of analyzing Compton data with COSI.
  - The analysis tools used for DC1 are only preliminary (referred to as cosipy classic).
    - Developed by Thomas Siegert for analysis of the 2016 balloon data. 
  - Contains 3 straightforward examples of COSI’s science goals:
    - Extracting energy spectra from the Crab, Cen A, Cygnus X-1, and Vela.
    - Imaging bright point sources, such as the Crab and Cygnus X-1.
    - Imaging diffuse emission from the positron-electron annihilation 511 keV and Al-26 1.8 MeV gamma-ray lines.  
</details>

<details>
  <summary>Data Challenge 2 (<a href="https://github.com/cositools/cosi-data-challenges/tree/data_challenge_2.0">link</a>): March 2024</summary>
  
  - Focused on COSI SMEX mission.
  - First (alpha) release of cosipy. 
  - Data challenges for all the main science groups (none for dark matter and solar).
  - All models and challenges provided by respective COSI science teams.
  - Uses 3 months of observations, for an equatorial orbit at 550 km, with a zenith pointing. 
  - All background components are included, except for SAA passage (i.e. trapped cosmic rays).
    - Background also includes time variability from changing geomagnetic cutoff.
  - We simulated 12 background components, and 30 unique sources, running 49 different source simulations in total (using multiple models for some of the sources).
  - Contains 8 main tutorials demonstrating all the tools/methods needed for completing the challenges, included as part of the cosipy release:
    - dataIO
    - detector response
    - GRB localization (TS maps)
    - GRB spectral fit
    - Crab spectral fit
    - 511 spectral fit
    - Crab imaging
    - 511 imaging  
</details>

<details>
  <summary>Data Challenge 3 (<a href="https://github.com/cositools/cosi-data-challenges/tree/data_challenge_3.2">link</a>): April 2025</summary>
  
  - Focused on COSI SMEX mission.
  - Data challenges for all the main science groups (including dark matter), covering all of COSI's primary science objectives. 
  - All models and challenges provided by respective COSI science teams.
  - Used 3 months of observations, for an equatorial orbit at 530 km.
  - Simulations include rocking of instrument:
    - Pointing changes between +/- 22 degrees every 12 hrs, with 8 minute transition time. 
  - Used detailed COSI SMEX mass model.
  - Simulated all background components in low-Earth orbit, including variability from geomagnetic cutoff, long-term buildup, and full SAA passage.
    - Background also includes the Galactic diffuse continuum for the first time. 
  - New methods in both MEGAlib and cosipy to account for Earth occultation with a non-zenith pointing. 
  - First time including polarization.
  - Restructuring and refinement of the cosi-data-challenges repository.
  - Simulated 45 unique sources, running 75 different source simulations in total (using multiple models for some of the sources).
  - Numerous improvements to cosipy:
    - First version of source injector.
    - New implementation of Earth occultation in point source response.
    - First polarization tools.
    - New methods to estimate the background for continuum sources and line sources.
    - Refinements and further developments of imaging class.
    - New extended source response class.
  - Contains 4 new tutorials (in addition to the ones released with DC2) demonstrating the tools/methods needed for completing the challenges, included as part of the cosipy release:
    - Source injector
    - Polarization (ASAD method)
    - Continuum background estimation
    - Line background estimation  
</details>

<details>
  <summary>Data Challenge 4 (<a href="https://github.com/cositools/cosi-data-challenges/tree/data_challenge_4.2">link</a>): May 2026</summary>
 
  - First time using a realistic mock dataset:
    - Includes 64 sources plus total background, distributed in weekly data files.
    - The DC4 mock dataset is comprised of a combination of simulations from DC3 and new simulations for DC4.
    - For DC4 we produced 24 new source simulations plus updated simulations for most background components. 
    - DC4 uses the same inputs as DC3, i.e., same mass model, orientation file, detector effects engine, etc.
    - Response files are also the same, but the formatting has been optimized.
  - Substantial changes to cosipy, including:
    - Refactored the entire library to improve modularity by implementing an interface-based design. As the codebase continues to grow in complexity, this was necessary to ensure long-term maintainability and sustainability.
    - Optimized many components of the code to improve performance and reduce memory usage. 
    - Introduced unbinned analysis for the first time, employing a neural network–based response approximation and background estimation. 
    - Improvements to all background estimation tools (continuum, line, transient).
    - Added the ability to fit multiple background components.
    - Introduced more data selection methods.
    - Introduced initial tools enabling phase-resolved analysis. 
    - Expanded and enhanced the available toolset.        
  - Results are summarized in the DC4 paper (Karwin et al. 2026, submitted to ApJS).

</details>

<details>
  <summary>Data Challenge 5 (current release): January 2027</summary>
  
  - Final release before launch :rocket:!
  - Designed as a realistic, end-to-end science exercise.
  - Blind mock dataset with 3 months of exposure:
    - No information about the simulated sources is provided, other than the start times of the bursts and solar flares.
    - A starting source catalog (astromodels YAML file) mimics an initial model of the astrophysical sky.
  - Opportunity to develop the science team's workflow for constructing and maintaining a COSI source catalog.
  - First release of background models, together with recommendations for treating the background in different types of analyses.
  - First distribution of COSI data products through NASA HEASARC.

</details>

## Citing 
If you make use of any of the data products from the COSI Data Challenges in a publication, please provide a link to this page and cite the following:
1. The COSI Data Challenges paper: Karwin+26 (arXiv link to be added)
2. The Zenodo release of the COSI Data Challenges: [Karwin+26](https://doi.org/10.5281/zenodo.20602657)
3. The cosipy analysis library: [Martinez-Castellanos+23](https://pos.sissa.it/444/858) 
