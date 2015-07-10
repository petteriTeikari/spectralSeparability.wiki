# Spectral Separability Analysis

Small program <code>"<a href="https://github.com/petteriTeikari/twoPhotonVessels/blob/master/2PFM_spectralAnalysis/analyzeSpectralCharacteristics_FV1000MPE.m">analyzeSpectralCharacteristics_FV1000MPE.m</a>"</code> plotting spectral transmission of Olympus FV1000MPE 2-photon microscopy system, and typical fluorophores used in experiments.

With these spectral templates we can analyze spectral separability index _X<sub>ijk</sub>_ defined by Oheim et al. (2010) [1], {discussed also in Oheim et al. (2014) [2]}

![spectral separability index](https://dl.dropboxusercontent.com/u/6757026/githubFigures/oheim2014_spectralSeparabilityIndex.png)

The following shows a simplified light path of the Olympus FV1000MPE system (taken from <a href="http://www.med.und.edu/imaging/olympus_fv1000_mpe_basic_user_guide.pdf">here</a>

![Lightpath 1]
(https://dl.dropboxusercontent.com/u/6757026/githubFigures/olympusFV1000MPE_opticalSetup2.png)

Check desired emission channel boxes to activate
* RXD1: Violet
  (420-460nm)
* RXD2: Green
  (495-540nm)
* RXD3: Long Pass
  (380-560nm)
* RXD4: Red
  (575-630nm)

Alternative representation found also from <a href="https://pixel.univ-rennes1.fr/pdf/Light%20Pathway.pdf">here</a>

![Lightpath 2]
(https://dl.dropboxusercontent.com/u/6757026/githubFigures/olympusFV1000MPE_opticalSetup.png)



## Spectral unmixing

Might be tricky with limited amount of channels, thus the option would to optimize the used fluorescent probes.

![ICA Unmixing](https://dl.dropboxusercontent.com/u/6757026/githubFigures/dao2014_ICAunmixing.png)
Dichroic mirror cutoff frequency optimization process (Dao et al. 2014)

## References

Dao L, Lucotte B, Glancy B, Chang L-C, Hsu L-Y, Balaban R s. 2014. Use of independent component analysis to improve signal-to-noise ratio in multi-probe fluorescence microscopy. Journal of Microscopy 256:133–144. http://dx.doi.org/10.1111/jmi.12167.

Oheim M. 2010. Instrumentation for Live-Cell Imaging and Main Formats - Springer. In: Papkovsky, DB, editor. Humana Press. Methods in Molecular Biology 591. http://dx.doi.org/10.1007/978-1-60761-404-3_1.

Oheim M, van ’t Hoff M, Feltz A, Zamaleeva A, Mallet J-M, Collot M. 2014. New red-fluorescent calcium indicators for optogenetics, photoactivation and multi-color imaging. Biochimica et Biophysica Acta (BBA) - Molecular Cell Research 1843. Calcium Signaling in Health and Disease:2284–2306. http://dx.doi.org/10.1016/j.bbamcr.2014.03.010.
