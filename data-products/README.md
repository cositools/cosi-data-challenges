# Data Products

### Simulated Data

We simulated 3 months of exposure for an equatorial orbit at 530 km. The simulations mimic the actual time-dependence of the instrument's pointing on the sky. The instrument rocks between $\pm 22^\circ$ from the Earth zenith every 12 hours, with a slewing time of 8 minutes. This is similar to the pointing strategy for the actual satellite mission, with the exception that the solar panels may need to be rotated based on the exposure to the Sun, which will affect the slewing time (expected to be between $\sim 4 - 12$ minutes). The orbital period is 1.59 hrs. With this pointing strategy, COSI will observe the entire sky every day. The right panel in the figure below shows the pointing of the instrument's z-axis as a function of time for the first 24 hours, in Galactic coordinates. Note that the dotted curve corresponds to the slewing of the instrument.

<p align="center">
<img width="850"  src="images/cosi_pointing.png">
</p>

The simulations employ [MEGAlib](https://github.com/zoglauer/megalib) (*develop-cosi* branch) via the COSI simulation pipeline ([cosi-sim](https://github.com/cositools/cosi-sim)), using version 21 of the COSI-SMEX mass model ([massmodel-cosi-dc3](https://github.com/cositools/massmodel-cosi-dc3)). The far left image below shows the mass model plotted with MEGAlib's *geomega*. In addition to the payload, the satellite mass is also included, below the payload interface plate. For comparison, we also show a schematic of the payload (middle) and a recent photo of the assembled flight model germanium detectors (right).

<p align="center">
<img width="1000"  src="images/mass_model_DC3.png">
</p>

For the source simulations (with *cosima*) we use the COSISMEX.sim.geo.setup version of the mass model. For the event reconstruction (with *revan*) we use the COSISMEX.analysis.geo.setup version of the mass model. The primary difference between the two mass models is how they handle the detector resolution and response. The simulation model uses a 2048-strip detector, which allows for the simulations to track the photon and particle interactions with very high precision, thus resulting in an idealized depth and energy resolution. In contrast, the analysis model employs a 64-strip detector that reflects actual hardware performance, incorporating measured energy and depth resolution. Since detector effects and hit clustering are applied in *revan*, using the analysis model ensures that the detector response is accurately represented. 

We simulate energies between 100 keV - 10 MeV. Note that COSI's nominal energy range is 200 keV - 5 MeV, but we used an upper bound of 10 MeV in order to account for energy dispersion. Earth occultation is accounted for in the simulations by blocking all photons with arrival directions beyond $\mathrm{\sim 113^\circ}$ of the Earth zenith (see [here](../earth-occultation/README.md) for more details). Events that occur during the passage of the South Atlantic Anomaly (SAA) are removed. We only select photons corresponding to Compton events. The full configuration files used for the event reconstruction (with *revan*) and extracting the data (with *mimrec*) can be found [here](https://github.com/cositools/cosi-sim/tree/main/cosi_sim/Input_Files/Configuration_Files/Data_Challenges/Data_Challenge_3). 

### Computing Resources
<div align="center">
<img width="1050"  src="images/clusters.png">
<div align="left">
  
Simulations for the COSI Data Challenges are run on high performance computing clusters. We have made extensive use of the [Discover cluster](https://www.nccs.nasa.gov/systems/discover) at NASA Goddard Space Flight Center (part of the NASA Center for Climate Simulation - NCCS), the [MOGON](https://docs.hpc.uni-mainz.de/docs/introduction/what-is-mogon/) cluster in Mainz, Clemson University's [Palmetto](https://docs.rcd.clemson.edu/palmetto/) cluster, and the NASA Advanced Supercomputing ([NAS](https://www.nas.nasa.gov/)) facility at Ames Research Center. We used 1000 parallel cores for most of the source simulations, which allowed us to simulate them in a fairly short time (typically less than ~10 minutes of total wall time per source). The background simulations are generally much more computationally intensive, with the extreme case being the SAA component, which required roughly 1.5M CPUh to simulate. The other background components required ~180k CPUh each.  

### Simulation Tools
The simulations employ [MEGAlib](https://github.com/zoglauer/megalib) via the Python-based COSI simulation pipeline, [cosi-sim](https://github.com/cositools/cosi-sim). Details regarding the specific MEGAlib version and configuration files are specified above. Model inputs for the simulations and the corresponding Data Challenges come from the COSI science team. All of the models used for past Data Challenges can be found in the source library of the cosi-sim tools ([link](https://github.com/cositools/cosi-sim/tree/main/cosi_sim/Source_Library)).  

### Data Format
The event data are provided in FITS file format, which contains all of the photon information for each reconstructed event. If you are unfamiliar with analysis of Compton data, we highly recommend reading the introduction page [here](../Compton-telescope-data-analysis-intro/README.md), which covers some of the fundamental topics. In short, the data for each reconstructed photon event is described in terms of four axes: energy, time, Compton scattering angle (&phi;), and event circle axis (&psi; &chi;). For Compton data, photons occupy what is known as the Compton data space, which is a 3-dimensional space defined by the axes &phi;, &psi;, and &chi;, where &psi; and &chi; are the angles defining the vector that points from the location of the second detector hit to the location of the first detector hit. A reconstructed photon event corresponds to a so-called event circle on the sky, where the axis of the circle is given by the &psi; &chi; vector, and the radius of the circle is given by the Compton scattering angle &phi;. For the actual data analysis, &psi; and &chi; are defined using a healpix grid, allowing us to reduce this to a single dimension (&psi; &chi;), i.e. the healpix pixel number.  

### Accessing the Data

The DC5 data products are distributed through the NASA High Energy Astrophysics Science Archive Research Center ([HEASARC](https://heasarc.gsfc.nasa.gov/)). They include the mock dataset, the spacecraft orientation files, the instrument response files, the background models, and the starting source catalog. The data products are provided primarily in FITS format, with the exception of the starting source catalog, which is provided as an astromodels YAML file together with its associated input files.

> **Placeholder:** Detailed instructions for accessing the DC5 data products through HEASARC will be added here.

<details>
  <summary>Accessing data from previous Data Challenges (Wasabi)</summary>

The data products from previous Data Challenges (DC2–DC4) are hosted on [Wasabi](https://console.wasabisys.com/file_manager/cosi-pipeline-public?region=us-west-1), and they can be downloaded using the command below:
<pre>
AWS_ACCESS_KEY_ID=GBAL6XATQZNRV3GFH9Y4 AWS_SECRET_ACCESS_KEY=GToOczY5hGX3sketNO2fUwiq4DJoewzIgvTCHoOv aws s3api get-object  --bucket cosi-pipeline-public --key full/path/your_file --endpoint-url=https://s3.us-west-1.wasabisys.com your_file
</pre>
Note that you must replace 'full/path/your_file' (after '--key') and 'your_file' (at the end) with the actual path and file name. The paths and file names for previous releases are given on the respective release pages (see [Releases](../README.md#releases)).

Alternatively, cosipy has a utility function that can be used for downloading files. Many of the example Jupyter notebooks use this method to access the relevant data. The usage is as follows:
<pre>
from cosipy.util import fetch_wasabi_file
  
fetch_wasabi_file('full/path/wasabi/file')
</pre>
Note that an error will be raised if the file already exists. To overwrite the existing file, pass the keyword ``override=True``.   

</details>

### Mock Dataset

The DC5 mock dataset is intended to mimic the real flight data for 3 months of observations. It includes the emission from all simulated astrophysical sources together with the full background. **DC5 is a blind challenge, and so no information about the simulated sources is provided** (other than the trigger times of the bursts, which are given in the GRB tab of the [Data Challenges](../README.md#data-challenges) section). Note that the simulated sky is not intended to be complete, i.e. we did not attempt to include every source expected to be detected by COSI.

> **Placeholder:** The file names and organization of the mock dataset on HEASARC will be added here.

### Starting Source Catalog

As a starting point for the analysis, we provide a source catalog in the form of an [astromodels](https://astromodels.readthedocs.io/en/latest/) YAML file. It is intended to mimic an initial model of the COSI sky based on prior knowledge from other instruments. By design, the catalog is incomplete and imperfect with respect to the contents of the mock dataset, which mimics the analysis of the real flight data (see the [Data Challenges](../README.md#data-challenges) section).

### Additional Files

The data analysis also requires spacecraft orientation files, response files, and background models. Information for these files is provided in the tabs below. 

<details>
  <summary>Orientation Files</summary>
  
Spacecraft orientation files are provided with 1 second and 15 second time binning. Note that the orientation files have a known limitation related to Earth's rotation, as described in the [Known Caveats and Limitations](../README.md#known-caveats-and-limitations) section. 

> **Placeholder:** The orientation file names on HEASARC will be added here.
</details>

<details>
  <summary>Response Files</summary>
  
**Detector Response Files:** <br />
Response26Al.o4.e1805_1812.s10036231691364.m1045.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
Response44Ti.o4.e1154_1160.s9607532021290.m1215.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
Response511.o4.e509_513.s20881894470591.m2555.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
Response60FeHigh.o4.e1329_1336.s10201526728102.m1287.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
Response60FeLow.o4.e1170_1176.s9552269354945.m1188.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
ResponseContinuum.o3.e100_10000.b10log.s10396905069491.m2284.filtered.nonsparse.binnedimaging.imagingresponse.h5 <br />
ResponseContinuum.o3.pol.e200_10000.b4.p12.relx.s10396905069491.m420.filtered.binnedpolarization.11D.h5 <br />

**Extended Source Response Files:** <br />
extended_source_response_511_merged.h5.gz <br />
extended_source_response_continuum_merged.h5.gz <br />
extended_source_response_Al26_merged.h5.gz <br />
extended_source_response_Ti44_merged.h5.gz <br />
extended_source_response_Fe60_low_merged.h5.gz <br />
extended_source_response_Fe60_high_merged.h5.gz <br />

Note: These file names will be updated to match the corresponding file names in HEASARC.
</details>

<details>
  <summary>Background Models</summary>
  
The background models are described in detail in the [background-models](../background-models/README.md) directory. They are organized by analysis energy range (continuum, 1157 keV, 1173 keV, 1333 keV, and 1809 keV, with 511 keV coming soon), with one file per background component (EGB, Galactic diffuse emission, albedo photons, albedo cosmic rays, primary positrons, other instrumental components, and SAA protons). 

> **Placeholder:** The background model file names on HEASARC will be added here.
</details>
