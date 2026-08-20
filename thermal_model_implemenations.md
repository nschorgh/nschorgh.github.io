
Surface Energy Balance Models for Planetary Surfaces
====================================================

listed in approximately chronological order based on when they first appeared

3D Surface Energy Balance Models
--------------------------------

These models include direct solar irradiance, subsurface heat storage, terrain shadowing, and terrain irradiance.  

* Diviner thermal model, [Paige et al. (2010), suppl.](https://doi.org/10.1126/science.1187726)  
random rays that sample terrain irradiance

* [Rozitis & Green (2011)](doi:10.1111/j.1365-2966.2011.18718.x)

* Schörghofer  
multigrid accelerated horizons, viewfactor based terrain irradiance  
https://github.com/nschorgh/Planetary-Code-Collection

* Rubanenko  
https://github.com/liorruba/thermal_model

* [Gläser & Gläser (2019)](https://doi.org/10.1051/0004-6361/201935514)  

* Oxford3D, King et al. (2020)  
https://github.com/tw7044/O3DTM

* NIMBUS Davidsson (JPL) ~2021

* [Durga Prasad et al. (2022)](https://doi.org/10.1029/2021EA001968)  
COMSOL-based

* python-flux [Potter et al. (2023)](https://doi.org/10.1016/j.jcpx.2023.100130)  
Fast terrain irradiance method based on hierarchic compression of viewfactor matrix;
links to Embree or CGAL  
https://github.com/sampotter/fluxpy  
Faster re-implementation using new butterfly library by Bertone    
https://github.com/steo85it/butterflux

* [Formisano et al. (2024)](https://doi.org/10.1016/j.pss.2024.105969)  
COMSOL-based

* MoCSI, [Schukart et al. (2026)](https://doi.org/10.1051/0004-6361/202557178)  
https://gitlab.git.nrw/uni-ms/ag-gundlach/public/mocsi

* TEMPEST: A Modular Thermophysical Model for Airless Bodies with Support for Surface Roughness and Non-Periodic Heating  
https://github.com/duncanLyster/TEMPEST/

* PTM3D Hayne et al.  
links to Embree, uses GPUs

* Rubanenko AI-drafted model   
OptiX ray-tracing engine, uses GPUs 

(Note: Most of these models are limited to small domains <~50,000 facets, because the numerical methods they use do not scale well.)


Dedicated Terrain Shadowing Models
--------------

* IllumNG [Mazarico et al. (2011)](https://doi.org/10.1016/j.icarus.2010.10.030), [Mazarico et al. (2018)](https://doi.org/10.1016/j.asr.2018.08.022)  
terrain shadowing and direct irradiance for very large domains (~10^9 facets)

* [O'Brien & Byrne (2022)](https://doi.org/10.3847/PSJ/ac9e5b)
finds doubly-shadowed regions  
https://github.com/pcobrien/DoubleShadows/

* [Tong et al. (2023)](https://doi.org/10.1016/j.icarus.2022.115302)  
terrain shadowing with LOLA data



Scattered Illumination (incomplete list)
-----------------------------

* [Mahanti et al. (2022)](doi: 10.1109/LGRS.2022.3166809)  
short-wavelength secondary illumination (for ShadowCam)  

* shadepy  
https://github.com/steo85it/shapespy  

* Yin et al. (2024)  

* Zhong et al. (2025)

* [Qian et al. (2025)](https://doi.org/10.1016/j.icarus.2025.116494)  
shape-from-shading in shadowed regions



1D Thermal Models with Radiative Cooling
----------------------------------------

* KRC - [Mars Kieffer (1977)](https://doi.org/10.1029/JS082i028p04249), [Kieffer (2013)](https://doi.org/10.1029/2012JE004164)  
still widely used in Mars community, explicit time step  
https://krc.mars.asu.edu/

* Spencer (1989)  
still widely used in asteroid community, explicit time step  
https://www2.boulder.swri.edu/~spencer/thermprojrs/

* [Schorghofer & Khatiwala (2024)](https://doi.org/10.3847/PSJ/ad4351) - dates back to 2001   
semi-implicit solver   
https://github.com/nschorgh/MSIM (Mars)  
https://github.com/nschorgh/Planetary-Code-Collection (airless bodies)   

* MARSTHERM  Putzig et al. (2013)  
explicit time step  
https://marstherm.psi.edu/

* heat1d  [Hanye et al. (2017)](https://doi.org/10.1002/2017JE005387)  
includes iterative and semi-implicit solvers    
https://github.com/phayne/heat1d

* MultIHeatTS [Mergney & Schmidt (2024)](https://doi.org/10.3847/PSJ/ad6d6e)    
fully implicit solver
https://gitlab.dsi.universite-paris-saclay.fr/cyril.mergny/multiheats

(Note: There are many more 1d model implementations.)


---

_compiled by Norbert Schörghofer in 2026.
For additions or corrections email me._
