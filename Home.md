# Spectral Separability Analysis

## Background

Small program <code>"<a href="https://github.com/petteriTeikari/twoPhotonVessels/blob/master/2PFM_spectralAnalysis/analyzeSpectralCharacteristics_FV1000MPE.m">analyzeSpectralCharacteristics_FV1000MPE.m</a>"</code> plotting spectral transmission of Olympus FV1000MPE 2-photon microscopy system, and typical fluorophores used in experiments.

With these spectral templates we can analyze spectral separability index _X<sub>ijk</sub>_ defined by Oheim et al. (2010), {discussed also in Oheim et al. (2014)}

![spectral separability index](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/oheim2014_spectralSeparabilityIndex.png)

The following shows the simplified light path of the Olympus FV1000MPE system (taken from <a href="http://www.med.und.edu/imaging/olympus_fv1000_mpe_basic_user_guide.pdf">here</a>)

![Lightpath 1]
(https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/olympusFV1000MPE_opticalSetup3.png.png)

Alternative representation found also from <a href="https://pixel.univ-rennes1.fr/pdf/Light%20Pathway.pdf">here</a>

This can be further simplified to 4 channels, and their respected emission filters, 2 dichroic mirrors (1st separates RXD1 and RXD2), and one barrier filter (separates RXD1&RXD2 from RXD3&RXD4)

![Simplified Schematic](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/simplified_2PM_schematic.png)

And then we could optimize our filters according to the fluorophores, or fluorophores based on our filters:

![Xijk Example](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/spectralSeparabilityExample.png)

The 2-photon excitation spectra are not published as well as the single-photon ones, but they can be added for example from new published papers (e.g. Mütze et al. 2012) and graphically extracting from Olympus:

![Two-photon fluorescence excitation spectra for a number of common fluorophores](http://www.olympusmicro.com/primer/techniques/fluorescence/multiphoton/images/multifigure7.jpg)
![2PM Fluorophores](https://www.dropbox.com/s/zp2bh2mzgbzskbb/2PM_fluorophores.png?dl=0)
<br><i>Figures from: http://www.olympusmicro.com/primer/techniques/fluorescence/multiphoton/multiphotonintro.html</i>

## Tissue attenuation

Additionally we can add information about the typical absorbers (blood and water) to guide or choice of excitation wavelength

![NIR Window (Doane and Burda, 2012)](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/NIR-Window1.png)
<i>The spectral response of oxygenated hemoglobin, deoxygenated hemoglobin, and water as a function of wavelength. The red highlighted area indicates the biological optical window where adsorption due to the
body is at a minimum. Figure from Doane and Burda (2012)</i>

![NIR Window (Horton et al., 2013)](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/NIR-Window2.png)
<i>Wavelength-dependent attenuation length in brain tissue and measured laser characteristics. <b>a</b>, Attenuation spectrum of a tissue model based on Mie scattering and water absorption, showing the absorption length of water (la, blue dashed line), the scattering length of mouse brain cortex (ls, red dashed-dotted line), and the combined effective attenuation length (le, green solid line). The red stars indicate the attenuation lengths reported for mouse cortex in vivo from previous work [Kobat et al., 2009]. The figure hows that the optimum wavelength window (for three-photon microscopy) in terms of tissue penetration is near <b>1,700</b> nm when both tissue scattering and absorption are considered. Figure from Horton et al. (2013)</i>

![Predicted photon transmission properties of biological tissue as a function of scatter](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/Lim2003_photonTransportModel.png)
<i>Predicted photon transmission properties of biological tissue as a function of scatter, H2O-to-Hb ratio, and thickness. (A) The illumination/detection geometry used for predicting the performance of Quantum Dots (QDs) for reflectance fluorescence imaging. (B) Using the model geometry shown in A, the relative number of transmitted photons as a function of wavelength was simulated on tissues of high H<sub>2</sub>O-to-Hb ratio (left panels) or high Hb-to-H<sub>2</sub>O ratio (right panels), at tissue thicknesses of 0.25 cm (thick solid line) or 1 cm (dashed line). Simulated tissues exhibited either wavelength-independent scatter (upper panels) or wavelength-dependent scatter (lower panels). The analysis identified four possible transmission bands (black bars below ordinate) as described in the text. The arrow above each transmission band identifies the peak QD emission wavelength used for subsequent analysis. Figure from Lim et al. (2003)</i>

## Results

With four different fluorophores and four different channels we can get the following 4 x 4 matrix with a colormap

![Xijk Matrix](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/Xijk_ImageMatrixInit.png)

It is probably more intuitive to see the spectra involved in the computation (fluorophore emission x channel sensitivity), with each channel normalized to one (note, the sum could be one as well):

![Xijk Spectral Plot](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/Xijk_SpectralPlotInit.png)
<i>We can for example notice that the OGB-1 is strong both on RXD2 and RXD3 with our current filter configuration. OGB-1 has also so broad emission spectrum that it leaks even to RXD4 channel without an additional dichromic mirror (which in practice is SDM560 passing wavelengths below 560 nm to RXD1 and RXD2)</i>

The addition of the SDM560 barrier filter does not do that much in the end in practice for the separability

![Xijk Spectra with SDM560 barrier filter](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/Xijk_SpectralPlot_withSDM560.png)

<i>Note, the computations are conceptual now as the absolute emission powers are not considered with the absolute excitation sensitivity.

The separability for our fluorophores can be significantly improved by changing the second dichroic mirror (570 nm) to a higher edge wavelength (<a href="https://www.chroma.com/products/parts/t635lpxr">630 nm from Chroma</a>, the intersection of Alexa Fluor 633 and SR-101 is at 626 nm)

![4x4 Matrix, new dichroic](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/Xijk_SpectralPlot_630nmDichroic.png)


## Spectral unmixing

For some background see for example:

* Zeiss, Education in Microscopy and Digital Imaging, http://zeiss-campus.magnet.fsu.edu/articles/spectralimaging/introduction.html
* Olympus, Spectral Bleed-Through Artifacts in Confocal Microscopy, http://www.olympusconfocal.com/theory/bleedthrough.html
* Olympus, Fluorophores for Confocal Microscopy, http://www.olympusconfocal.com/theory/fluorophoresintro.html

Might be tricky with limited amount of channels, thus the option would to optimize the used fluorescent probes.

![ICA Unmixing](https://github.com/petteriTeikari/spectralSeparability/blob/master/figures/dao2014_ICAunmixing.png)
Dichroic mirror cutoff frequency optimization process (Dao et al. 2014)

## References

Dao L, Lucotte B, Glancy B, Chang L-C, Hsu L-Y, Balaban R s. 2014. Use of independent component analysis to improve signal-to-noise ratio in multi-probe fluorescence microscopy. Journal of Microscopy 256:133–144. http://dx.doi.org/10.1111/jmi.12167.

Doane TL, Burda C. 2012. The unique role of nanoparticles in nanomedicine: imaging, drug delivery and therapy. Chem. Soc. Rev. 41:2885–2911. http://dx.doi.org/10.1039/C2CS15260F.

Horton NG, Wang K, Kobat D, Clark CG, Wise FW, Schaffer CB, Xu C. 2013. In vivo three-photon microscopy of subcortical structures within an intact mouse brain. Nature Photonics 7:205–209. http://dx.doi.org/10.1038/nphoton.2012.336.

Kobat D, Durst ME, Nishimura N, Wong AW, Schaffer CB, Xu C. 2009. Deep tissue multiphoton microscopy using longer wavelength excitation. Opt. Express 17:13354–13364. http://dx.doi.org/10.1364/OE.17.013354.

Lim YT, Kim S, Nakayama A, Stott NE, Bawendi MG, Frangioni JV. 2003. Selection of quantum dot wavelengths for biomedical assays and imaging. Mol Imaging 2:50–64. http://dx.doi.org/10.1162/153535003765276282, http://www.ncbi.nlm.nih.gov/pubmed/12926237.

Mütze J, Iyer V, Macklin JJ, Colonell J, Karsh B, Petrášek Z, Schwille P, Looger LL, Lavis LD, Harris TD. 2012. Excitation Spectra and Brightness Optimization of Two-Photon Excited Probes. Biophys J 102:934–944. http://dx.doi.org/10.1016/j.bpj.2011.12.056.

Oheim M. 2010. Instrumentation for Live-Cell Imaging and Main Formats - Springer. In: Papkovsky, DB, editor. Humana Press. Methods in Molecular Biology 591. http://dx.doi.org/10.1007/978-1-60761-404-3_1.

Oheim M, van ’t Hoff M, Feltz A, Zamaleeva A, Mallet J-M, Collot M. 2014. New red-fluorescent calcium indicators for optogenetics, photoactivation and multi-color imaging. Biochimica et Biophysica Acta (BBA) - Molecular Cell Research 1843. Calcium Signaling in Health and Disease:2284–2306. http://dx.doi.org/10.1016/j.bbamcr.2014.03.010.