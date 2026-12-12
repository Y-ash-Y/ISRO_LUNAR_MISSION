# Mapping the Moon with Chandrayaan-2

**Lunar elemental mapping from five years of CLASS X-ray fluorescence observations**  
IIT Kanpur · Team 30 · Inter IIT Tech Meet 13.0 · ISRO problem statement

[Read the 28-page report](ISRO_ENDTERM.pdf) · [How the maps were made](#how-the-maps-were-made) · [Guide to the figures](#guide-to-the-figures)

Can X-ray spectra distinguish the Moon’s dark volcanic plains from its brighter highlands? We compared the strengths of elemental emission lines recorded by the Chandrayaan-2 Large Area Soft X-ray Spectrometer (CLASS). The two maps below show the clearest contrast. **Mg/Si was generally higher in the lunar maria, while Al/Si was higher in the highlands.**

| Magnesium to silicon (Mg/Si) | Aluminium to silicon (Al/Si) |
|:---:|:---:|
| [![Mg/Si measurements along orbital tracks on the lunar surface](docs/figures/mg-si.png)](docs/figures/mg-si.png) | [![Al/Si measurements along orbital tracks on the lunar surface](docs/figures/al-si.png)](docs/figures/al-si.png) |

*Figure 11, page 20 of the [team report](ISRO_ENDTERM.pdf). Select either map for the full image. Each map has its own colour scale. Grey areas show the underlying lunar basemap where no ratio is plotted.*

## What the spectra revealed

- **Terrain differences.** The contrasting Mg/Si and Al/Si patterns are consistent with magnesium-rich basalts in the maria and aluminium-rich rocks in the highlands. Ca/Si showed less regional variation in the available observations.
- **Uneven coverage.** CLASS detected magnesium, aluminium and silicon more widely than titanium, iron, calcium, chromium or oxygen. A missing peak leaves the corresponding ratio unknown.
- **Regional detail.** Overlapping orbital tracks let us compare local patterns at Mare Fecunditatis, Mare Vaporum, Mare Insularum and Copernicus crater.

## How the maps were made

Solar X-rays excite atoms in the lunar surface. The energy of the emitted X-rays helps identify each element. The measured intensity also depends on the incident solar spectrum, so comparing raw peak heights alone can distort the apparent composition.

| Stage | Method |
| --- | --- |
| Identify orbital passes | Use the periodic change in solar angle to group CLASS FITS observations by orbit. |
| Estimate background | Average nighttime spectra at solar phase angles of 91° or greater for each orbit, then subtract the background from daytime measurements. |
| Fit the spectrum | Model the continuum with a power law, fit multiple Gaussian peaks and normalise their amplitudes using the continuum at each line energy. |
| Calculate ratios | Require positive detections for both elements. Compare the normalised signals using silicon or oxygen as the reference. |
| Map overlapping tracks | Locate each footprint on a latitude-dependent grid using binary search, average overlapping measurements and overlay the results on a Lunar Reconnaissance Orbiter Camera (LROC) basemap. |
| Estimate uncertainty | Compute the standard error of the mean where a cell contains repeated observations. A single observation cannot provide this estimate. |

### What the map scales mean

The nominal CLASS footprint spans **12.5 × 12.5 km**. Adjacent passes cover some of the same terrain from slightly different positions. We assigned those observations to a **3.125 km grid** for the main subpixel maps and explored **1.25 km spacing** in finer visualisations.

A finer grid gives more locations at which to combine observations. It does not establish that CLASS can independently resolve features as small as each grid cell. Local coverage and the geometry of the overlaps affect how much detail a region supports.

## Guide to the figures

| Report pages | What to look for |
| --- | --- |
| 9–17 | Orbit selection, background estimation, spectral fitting and grid construction |
| 18–19 | X-ray fluorescence catalogue, coverage for eight elements and grid comparison |
| 20–21 | Global elemental ratios and the 3.125 km maps |
| 22–23 | Uncertainty maps and distributions |
| 23–25 | Regional comparisons across three maria and Copernicus crater |
| 26–28 | Workflow diagram, limitations, future work and references |

## Scope and limitations

The maps show relative X-ray line intensities. Converting them to absolute elemental abundances would require additional calibration. Limited simultaneous Solar X-ray Monitor (XSM) coverage led us to use a power-law continuum for the full CLASS analysis. Sparse nighttime observations also constrained background estimation.

This repository archives the [original team submission](ISRO_ENDTERM.pdf) and the two maps reproduced above. The processing scripts and raw mission observations are outside this archive.
