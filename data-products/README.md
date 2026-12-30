# Data Products

### Simulated Data

We simulated 3 months of exposure for an equatorial orbit at 530 km. The simulations mimic the actual time-dependence of the instrument's pointing on the sky. The instrument rocks between $\pm 22^\circ$ from the Earth zenith every 12 hours, with a slewing time of 8 minutes. This is similar to the pointing strategy for the actual satellite mission, with the exception that the solar panels may need to be rotated based on the exposure to the Sun, which will affect the slewing time (expected to be between $\sim 4 - 12$ minutes). The orbital period is 95 minutes. With this pointing strategy, COSI will observe the entire sky every day. The right panel in the figure below shows the pointing of the instrument's z-axis as a function of time for the first 24 hours, in Galactic coordinates. Note that the dotted curve corresponds to the slewing of the instrument.

<p align="center">
<img width="850"  src="images/cosi_pointing.png">
</p>

The simulations employ [MEGAlib](https://github.com/zoglauer/megalib) (*develop-cosi* branch) via the COSI simulation pipeline ([cosi-sim](https://github.com/cositools/cosi-sim)), using version 21 of the COSI-SMEX mass model ([massmodel-cosi-dc3](https://github.com/cositools/massmodel-cosi-dc3)). The far left image below shows the mass model plotted with MEGAlib's *geomega*. In addition to the payload, the satellite mass is also included, below the payload interface plate. For comparison, we also show a schematic of the payload (middle) and a recent photo of the assembled flight model germanium detectors (right).

<p align="center">
<img width="1000"  src="images/mass_model_DC3.png">
</p>

For the source simulations (with *cosima*) we use the COSISMEX.sim.geo.setup version of the mass model. For the event reconstruction (with *revan*) we use the COSISMEX.analysis.geo.setup version of the mass model. The primary difference between the two mass models is how they handle the detector resolution and response. The simulation model uses a 2048-strip detector, which allows for the simulations to track the photon and particle interactions with very high precision, thus resulting in an idealized depth and energy resolution. In contrast, the analysis model employs a 64-strip detector that reflects actual hardware performance, incorporating measured energy and depth resolution. Since detector effects and hit clustering are applied in *revan*, using the analysis model ensures that the detector response is accurately represented. 

We simulate energies between 100 keV - 10 MeV. Note that COSI's nominal energy range is 200 keV - 5 MeV, but we used an upper bound of 10 MeV in order to account for energy dispersion. Earth occultation is accounted for in the simulations by blocking all photons with arrival directions beyond $\mathrm{\sim 113^\circ}$ of the Earth zenith (see [here](../earth-occultation/README.md) for more details). Events that occur during the passage of the South Atlantic Anomaly (SAA) are removed. We only select photons corresponding to Compton events. The full configuration files used for the event reconstruction (with *revan*) and extracting the data (with *mimrec*) can be found [here](https://github.com/cositools/cosi-sim/tree/main/cosi_sim/Input_Files/Configuration_Files/Data_Challenges/Data_Challenge_3). 

The DC5 mock dataset is intended to mimic the real flight data for 3 months of observations. The dataset includes the emission from all simulated astrophysical sources together with the full background. **DC5 is a blind challenge, and so no information about the simulated sources is provided** (other than the start times of the bursts, solar flares, and local particle events, which are given in the GRB and solar flare tabs of the [Data Challenges](../README.md#data-challenges) section). Note that the simulated sky is not intended to be complete, i.e. we did not attempt to include every source expected to be detected by COSI.

### Computing Resources
<div align="center">
<img width="1050"  src="images/clusters.png">
<div align="left">
  
Simulations for the COSI Data Challenges are run on high performance computing clusters. We have made extensive use of the [Discover cluster](https://www.nccs.nasa.gov/systems/discover) at NASA Goddard Space Flight Center (part of the NASA Center for Climate Simulation - NCCS), the [MOGON](https://docs.hpc.uni-mainz.de/docs/introduction/what-is-mogon/) cluster in Mainz, Clemson University's [Palmetto](https://docs.rcd.clemson.edu/palmetto/) cluster, and the NASA Advanced Supercomputing ([NAS](https://www.nas.nasa.gov/)) facility at Ames Research Center. We used 1000 parallel cores for most of the source simulations, which allowed us to simulate them in a fairly short time (typically less than ~10 minutes of total wall time per source). The background simulations are generally much more computationally intensive, with the extreme case being the SAA component, which required roughly 1.5M CPUh to simulate. The other background components required ~180k CPUh each.  

### Simulation Tools
The simulations employ [MEGAlib](https://github.com/zoglauer/megalib) via the Python-based COSI simulation pipeline, [cosi-sim](https://github.com/cositools/cosi-sim). Details regarding the specific MEGAlib version and configuration files are specified above. Model inputs for the simulations and the corresponding Data Challenges come from the COSI science team. All of the models used for past Data Challenges can be found in the source library of the cosi-sim tools ([link](https://github.com/cositools/cosi-sim/tree/main/cosi_sim/Source_Library)).  

## Data Products
For DC5, we are providing the 3-month mock dataset through NASA's High Energy Astrophysics Science Archive Research Center ([HEASARC](https://heasarc.gsfc.nasa.gov/)). The simulation is separated into daily Level 2 event files, with the necessary spacecraft orientation file for each day. We provide the COSI DC5 Master Catalog as a database table for the daily observation data which allows user access through HEASARC's standard search portals. We are also providing the instrument response, background models and source catalog through the HEASARC CALDB. The data products are provided in FITS format and follow all relevant FITS standards and conventions.

Due to the survey-mode observing strategy for COSI and the extended nature of the point source responses, it is not straightforward to extract event data for individual sources (spectra and lightcurves of bright-known sources will be provided as a Level 3 data product after launch). To analyze an individual source, a user will commonly need to download all 3 months of daily data, combine the observations, model the background and other bright sources, and perform a forward-folding analysis with the appropriate instrument response. Below we describe the products provided through HEASARC that are required for standard analysis routines.

### Daily Observations Files
The simulated observation data provided for DC5 is Level 2 event data that has been filtered and calibrated and is ready for scientific analysis. The Level 2 event data file names are in the form `csYYYYMMDD_gct_l2.fits.gz`, where `YYYYMMDD` is the 8-digit unique Observation ID for each day of data, `gct` identifies it as data from the Germanium Compton telescope (GCT), and `l2` identifies the Level 2 event data. The dates of the simulation span from 20280301 to 20280601.

Each daily FITS file contains only good Compton events. If you are unfamiliar with analysis of Compton data, we highly recommend reading the introduction page [here](../Compton-telescope-data-analysis-intro/README.md), which covers some of the fundamental topics. In short, the data for each reconstructed photon event is described in terms of four axes: energy, time, Compton scattering angle (&phi;), and event circle axis (&psi; &chi;). For Compton data, photons occupy what is known as the Compton data space, which is a 3-dimensional space defined by the axes &phi;, &psi;, and &chi;, where &psi; and &chi; are the angles defining the vector that points from the location of the second detector hit to the location of the first detector hit. A reconstructed photon event corresponds to a so-called event circle on the sky, where the axis of the circle is given by the &psi; &chi; vector, and the radius of the circle is given by the Compton scattering angle &phi;. For the actual data analysis, &psi; and &chi; are defined using a healpix grid, allowing us to reduce this to a single dimension (&psi; &chi;), i.e. the healpix pixel number.  

For more details on the FITS file format for the event data, as well as the spacecraft orientation files, response files, and background models, see the [Data Challenge 5 Data Users Guide on the HEASARC website](https://heasarcdev.gsfc.nasa.gov/uswds/mission-pages/docs/cosi/software/cosi_dc5_data_format.pdf).

### Spacecraft Orientation Files
With each daily observation file, we provide the spacecraft orientation file that includes the attitude and orbit information. This file follows the format of the Fermi-LAT spacecraft file, and two different temporal binnings are available: 1 second and 15 seconds. The 1 second binning may be optimal for analyzing transients on short timescales, but in general the 15 second binning is sufficient and is considered the default. Note that the orientation files have a known limitation related to Earth's rotation, as described in the [Known Caveats and Limitations](../README.md#known-caveats-and-limitations) section. 

### Master Catalog Database
Extracting more than one daily file from HEASARC is most easily done through the Master Catalog Database accessible through HEASARC's Xamin search portal. The parameters in the data base include Observation Start Time and Observation End Time allowing for users to select the full 3 months for a single zipped download, or a specific selection of dates within the 3-month window from from 20280301 to 20280601.

To analyze a transient/burst that is <24 hours in duration, a user will need to download a full day of data to extract the relevant time window in COSIPY. This can be done through the database by selecting a specific Start Time and End time, or by downloading the file directly from the FTP repository (see below).

Queries based on source position, energy, and exact times cannot be made at this time; however, additional data selections can be applied during data analysis in COSIPy. 

### Accessing the Data
The DC5 data is stored in the [HEASARC FTP repository](https://heasarc.gsfc.nasa.gov/FTP/cosi/simdata/obs/). The daily event data and spacecraft files are organized in the obs/ directory, which is divided into YYYY_MM subdirectories that are further divided into 24 hour observations with Observation IDs based on the day (YYYYMMDD). The structure of the COSI DC5 archive is shown below.

```
cosi/
└── simdata/
    └── obs/
        ├── 2028_03/
        │   └── 20280301/
        │       ├── auxil/
        │          ├── cs20280301_1s_spacecraft.fits.gz
        │          ├── cs20280301_1s_spacecraft.fits.gz
        │          └── cs20280301_cat.fits  
        │       └──  gct/ 
        │          └── cs20280301_gct_l2.fits.gz  
        │   └── 20280302/ 
        │          ├── cs20280302_1s_spacecraft.fits.gz 
        │          ├── cs20280302_1s_spacecraft.fits.gz
        │          └── cs20280302_cat.fits.gz  
        │       └──  gct/ 
        │          └── cs20280302_gct_l2.fits.gz 
        |   └── ... 
        ├── 2028_04/ 
        └── ... 
```

The easiest way to access the DC5 data is through HEASARC's [Xamin search portal](https://heasarc.gsfc.nasa.gov/xamin/) using the COSI DC5 Master Catalog that allows the user to specify the date range of interest. 
> **Placeholder:** Need to add more details once database is set up.

Beyond the Xamin tool, a user can also download data via command line once the directory or file is known. Users should refer to the HEASARC [Command-line Download documentation](https://heasarc.gsfc.nasa.gov/docs/cookbook/command_line_downloads.html) for details.


## CALDB Files

To analyze the data in COSIPy, an instrument response and background model are required. We also provide a source catalog as a starting point for analysis. 

```
caldb/
└── prelaunch/
    └── cosisim/
        └── dc5/    
            └── data/
               └── gct/
                  └── cpf/
                  │  ├── bkg/
                  │     ├── cs_continuum_bkg_albedo_gct.fits
                  |     ├── cs_continuum_bkg_albedophoton_gct.fits
                  |     ├── cs_continuum_bkg_cosmicphoton_gct.fits
                  |     ├── cs_continuum_bkg_cosmicrays_gct.fits
                  |     ├── cs_continuum_bkg_galdiff_gct.fits
                  │     └── ...
                  │  └── irfs/
                  |     ├── cs_continuum_response_gct_v00.fits
                  |     ├── cs_continuum_response_pol_gct_v00.fits
                  |     ├── cs_continuum_preconvolved_gct_v00.fits
                  |     ├── cs_511_response_gct_v00.fits
                  │     └── ...
                  └── pcf/
                  │  └── source_cat/
                  │     ├── dc5_catalog.yaml
                  │     ├── al26_ne2001.fits
                  │     ├── broad_bulge_511.fits
                  │     ├── casa_g16_distribution.fits
                  │     └── ... 
                  └── index/
```

### Response Files
  
**Detector Response Files:** <br />
cs_continuum_response_gct_v00.fits <br />
cs_continuum_response_pol_gct_v00.fits <br />
cs_511_response_gct_v00.fits <br />
cs_al26_response_gct_v00.fits <br />
cs_fe60high_response_gct_v00.fits <br />
cs_fe60low_response_gct_v00.fits <br />
cs_ti44_response_gct_v00.fits <br />

**Pre-convolved Response Files for Extended Source Analysis:** <br />
cs_continuum_preconvolved_gct_v00.fits <br />
cs_511_preconvolved_gct_v00.fits <br />
cs_al26_preconvolved_gct_v00.fits <br />
cs_fe60high_preconvolved_gct_v00.fits <br />
cs_fe60low_preconvolved_gct_v00.fits <br />
cs_ti44_preconvolved_gct_v00.fits <br />

### Background Models
  
The background models are described in detail in the [background-models](../background-models/README.md) directory. They are organized by analysis energy range: continuum, Ti-44 (1157 keV), Fe-60 low (1173 keV), Fe-60 high (1333 keV), Al-26 (1809 keV), and 511 keV. We provide with one file per background component (albdeo from cosmic rays, albedo photons, cosmic photons, cosmic rays, galactic diffuse, primary positrons, and SAA protons), as well as a total background model with all components combined for each energy range. This is a total of 48 files:

> **Placeholder:** The background model file names on HEASARC will be added here.

### Starting Source Catalog

The analysis of individual sources must account for the contributions of other sources since each Compton event circle can span a large region of the sky. As a starting point for the analysis, we provide a source catalog in the form of an [astromodels](https://astromodels.readthedocs.io/en/latest/) YAML file that allows users to model known bright sources. The provided source catalog is intended to mimic an initial model of the COSI sky based on prior knowledge from other instruments. By design, the catalog is incomplete and imperfect with respect to the contents of the mock dataset, which mimics the analysis of the real flight data (see the [Data Challenges](../README.md#data-challenges) section).

 
For more details on the FITS file format for the event data, as well as the spacecraft orientation files, response files, and background models, see the [Data Challenge 5 Data Users Guide on the HEASARC website](https://heasarcdev.gsfc.nasa.gov/uswds/mission-pages/docs/cosi/software/cosi_dc5_data_format.pdf).
