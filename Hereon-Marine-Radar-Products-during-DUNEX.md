[<img src="hereon_Logo_quer_02_rgb.png" height="80" padding-right="100"/>](https://hereon.de)
[<img src="DUNEXlogo_sidewriting.png" height="80" align="right"/>](https://uscoastalresearch.org/dunex) 

&nbsp;

The Helmholtz-Zentrum Hereon coherent-on-receive marine X-band radar provides binary raw data (processing level 0) which can be used to extract georeferenced space-time observations of the backscatter intensity and Doppler velocity (processing level 1) resulting from the surface scattering. Interpretation of this data then yields geophysical information (level 2) on wind, waves, currents and bathymetry.       

## Data overview   

| level 0 | level 1 | level 2 |
| ---     | ---     | ---     |
|[Radar raw data](#radar-raw-data)|[Cartesian image stacks](#cartesian-image-stacks) and [Time-range diagrams](Hereon-Marine-Radar-Products-during-DUNEX#time-range-diagrams) | [Surface features](Hereon-Marine-Radar-Products-during-DUNEX#surface-features) / [Depth maps](Hereon-Marine-Radar-Products-during-DUNEX#depth-maps) / [Current maps](Hereon-Marine-Radar-Products-during-DUNEX#current-maps) / [Dissipation transects](Hereon-Marine-Radar-Products-during-DUNEX#dissipation-transects) / [Directional wave spectrum](Hereon-Marine-Radar-Products-during-DUNEX#directional-wave-spectrum) |
|raw binary files containing I and Q channel as recorded by the the digitizer | Matlab or netcdf containers with processed and georeferenced data (backscatter intensity and Doppler velocity) | Geophysical quantities derived from the level 1 data |

## Products

### Surface features
**(level 2)**

The amplitude of the radar backscatter largely depends on the (small scale) surface roughness.  Therefore, running averages of Cartesian images of backscatter amplitude (or intensity) can be used do monitor surface features as shown in the following animation:  

[LINK TO VIDEO]()

Each video frame represents an average of 30 radar images (~60s) with a 1 image (~2s) step from frame to frame. 

You can see regions of enhanced surface roughness due to breaking waves in the surf zone.



### Depth maps
**(level 2)**

Since the radar is able to monitor wave propagation in space and time, and the propagation speed of waves in shallow water is dependent on the local water depth, the radar data can be used to estimate the local water depth. 

<img src="20211010_FRF_RDB.png" width="600" />

Radar derived bathymetry estimated from local phase gradients of the wave field.  Approx. 3 hrs continuous radar sampling (rotating mode) was used for this example. Different spatial window sizes were used for different regions indicated by the colored rectangles. 

### Current maps
**(level 2)**

An exploitation of the spatio-temporal wave propagation in the spectral domain via a three-dimensional Fast-Forier-Transformation (3D-FFT) yields the current which is affecting wave dispersion (through Doppler shifting the wave frequency). This can be used to obtain current fields (and also water depth). 

Animation: [https://youtu.be/TsDJZmOLK3w](https://youtu.be/TsDJZmOLK3w)

<img src="2021_10_10_14_00_01-Current_Map.png" width="600" />

Sample image of radar derived currents from ~ 10 min of continuous radar samples (rotating mode). The analysis windows are circles that circumscribe a square with a 96 pixel edge length. The currents were derived in conjunction with bathymetry using the 3D-FFT method.

### Dissipation transects
**(level 2)**

The [time-range diagrams](#time-range-diagrams) of Doppler velocity can be used to estimate the energy flux due to surface rollers and the associated dissipation of roller energy. This can then be used to compute the transformation of wave energy (or wave height) and dissipation along the static antenna view direction.

<img src="20211010T181849_FRF_Radar_Dissipation.png" width="600" />

Wave and Roller dissipation estimated from 8-min Doppler velocity measurements in static mode (antenna pointing to 96°, peak wave direction was 90°). The x-axis shows range, i.e. distance from radar. The coupled (1D) wave and roller energy flux balance equations are solved numerically to compute the energy flux and dissipation of wave energy from the spatial distribution of radar derived roller energy. Also shown is the [radar derived bathymetry](#depth-maps) estimated from the radar in the radar view direction.



### Directional wave spectrum
**(level 2)**

Animation: [https://youtu.be/tqOVVeNGPDo](https://youtu.be/tqOVVeNGPDo)

<img src="FRF_2021-10-10_14-00-01_144118_Wavenumber_Spectrum.png" width="600" />

Radar derived two-dimensional (2D) wave energy density wavenumber spectra based on ~ 10 min of continuous [radar samples](#cartesian-image-stacks) (rotating mode). The analysis window is a circle that circumscribes a square with a 512 pixel edge length.


### Cartesian image stacks
**(level 1)**

![Radar image sequence](20211010T100018_FRF_Radar_IntVel.MP4)

<!--Animation: [https://youtu.be/vOfyfTjn5Bs](https://youtu.be/vOfyfTjn5Bs)-->

<!--<img src="20211010T100018_FRF_Radar_IntVel.png" width="600" />-->


### Time-range diagrams
**(level 1)**

<img src="20211010T131820_FRF_RT_IntensDoppler_example.png" width="800" />

### Radar raw data
**(level 0)**

The radar records the in-phase (I) and quadrature (Q) channel of the digitized radar signal at a pulse-repetition-frequency of 2000 Hz and stores a total of 435 range cells with a length of 7.5 m each. This results in a maximum range of roughly 3.2 km. The radar was operated in different operation modes. The standard scanning (or rotating) mode and a static mode with antenna pointing in a specific direction.   