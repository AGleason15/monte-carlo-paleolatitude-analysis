# Monte Carlo analysis of paleolatitude differences at Walvis Ridge

**Could nine lava flows at one site and six at another give us latitude estimates 16° apart just by chance?**

As lava cools, it records the direction of Earth’s magnetic field. I use that direction to estimate where a site was relative to the equator millions of years ago. The field varies over time, so a handful of flows can give a misleading picture of its long-term average.

I adapted this notebook from my PhD research in geophysics at Stanford University. I changed the two paleolatitude estimates for this demonstration. All results below use those illustrative values.

| Site | Age (million years) | Independent flows | Illustrative paleolatitude |
| --- | ---: | ---: | ---: |
| U1575A | 83.6 | 9 | −25° |
| U1576B | 80.1 | 6 | −41° |

## How I tested the difference

The sites differ in age and location, so I would expect some separation even with perfect sampling. Interpolating between the 80 and 90 million year poles in [Vaes et al. (2023), Table 3](https://doi.org/10.1016/j.earscirev.2023.104547) gives an expected difference of **−2.84°**. I subtract U1575A from U1576B throughout.

I used the [THG24 geomagnetic field model](https://doi.org/10.1029/2024JB029502) in PmagPy to simulate 50,000 pairs of sites. In each trial, I averaged the magnetic directions as unit vectors at each site, converted the mean inclinations to paleolatitudes, and calculated the difference.

I then held the −16° gap fixed and varied the number of flows. The notebook tests 465 ways to divide up to 33 flows between the sites, with at least two per site. Each split has its own simulated range based on 250,000 trials.

## Reproducing the analysis

The three-cell Jupyter notebook includes all inputs and saved outputs. To rerun it, open the notebook in Jupyter with a Python 3.12 kernel. Run the following command in a temporary cell, restart the kernel, then run the three original cells in order.

```python
%pip install numpy matplotlib pandas scipy setuptools==80.9.0 pmagpy==4.3.11
```

The notebook sets both random seeds. A warning about missing Cartopy can be ignored here because neither plot uses maps.

## Results

### How unusual is a 16° gap?

The central 95% of simulated differences ranged from **−15.47° to +10.10°**. The illustrative gap falls just 0.53° beyond the lower limit. The result depends on the assumption that each flow records an independent sample of the field. The simulations hold the plate reconstruction fixed and omit measurement error.

![Histogram of 50,000 simulated gaps. The illustrative difference of −16° lies just left of the shaded central 95% interval.](histogram.png)

### How much does the split matter?

The first splits that put −16° outside the simulated range required **14 flows**. Seven flows at each site worked, as did eight at U1575A and six at U1576B. Reversing that second split put the gap back inside the range.

| U1575A | U1576B | Central 95% of simulated gaps | Where −16° falls |
| ---: | ---: | ---: | --- |
| 7 | 7 | −15.80° to +10.10° | Outside |
| 8 | 6 | −15.85° to +10.43° | Outside |
| 6 | 8 | −16.16° to +10.00° | Inside |

The orange outline marks the original nine and six flows. Dark blue marks the two minimum splits. This threshold describes a fixed gap under the model. It does not guarantee that 14 flows will reliably detect a real difference.

![Sampling grid with U1575A across the top and U1576B down the left. The 7/7 and 8/6 cells mark the minimum qualifying total.](sampling-grid.png)
