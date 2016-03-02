****Note: This page has been migrated to the PyAbel Documentation at https://pyabel.readthedocs.org. This page may be out of date!****


**Introduction**

The "Three Point" Abel transform method exploits the observation that the value of the Abel inverted data at any radial position ``r`` is primarily determined from changes in the projection data in the neighborhood of ``r``. This technique was developed by [Dasch, 1992 (Applied Optics, Vol 31, No 8, March 1992, Pg 1146-1152)](http://dx.doi.org/10.1364/AO.31.001146).

**How it works**

The projection data (raw data **P**) is expanded as a quadratic function of *r - r<sub>j</sub>* in the neighborhood of each data point in **P**. 
In other words, *P'(r) = dP/dr* is estimated using a 3-point approximation (to the derivative), similar to central differencing.
Doing so enables an analytical integration of the inverse Abel integral around each point *r<sub>j</sub>*. 
The result of this integration is expressed as a linear operator **D**, operating on the projection data **P** to give the underlying radial distribution **F**.

**When to use it**

Dasch recommends this method based on its speed of implementation, robustness in the presence of sharp edges, and low noise.
He also notes that this technique works best for cases where the real difference between adjacent projections is much greater than the noise in the projections. This is important, because if the projections are oversampled (raw data **P** taken with data points very close to each other), the spacing between adjacent projections is decreased, and the real difference between them becomes comparable with the noise in the projections. In such situations, the deconvolution is highly inaccurate, and the projection data **P** must be smoothed before this technique is used.

**Example**
```python
import numpy as np
import matplotlib.pyplot as plt
from abel.three_point import iabel_three_point

n = 101
r_max = 4
r = np.linspace(-1*r_max, r_max, n)
dr = r[1]-r[0]

fig, axes = plt.subplots(ncols = 2)
fig.set_size_inches(8,4)

axes[0].set_xlabel("Lateral position, x")
axes[0].set_ylabel("F(x)")
axes[0].set_title("Original LOS signal")
axes[1].set_xlabel("Radial position, r")
axes[1].set_ylabel("f(r)")
axes[1].set_title("Inverted radial signal")

Mat = np.sqrt(np.pi)*np.exp(-1*r*r)
AnalyticAbelMat = np.exp(-1*r*r)
DaschAbelMat = iabel_three_point(Mat, 50, dr)

axes[0].plot(r, Mat, 'r', label = r'$\sqrt{\pi}e^{-r^2}$')
axes[0].legend()

axes[1].plot(r, AnalyticAbelMat, 'k', lw = 1.5, alpha = 0.5, label = r'$e^{-r^2}$')
axes[1].plot(r, DaschAbelMat, 'r--', lw = 1.5, label = '3-pt Abel')

box = axes[1].get_position()
axes[1].set_position([box.x0, box.y0, box.width * 0.8, box.height])
axes[1].legend(loc='center left', bbox_to_anchor=(1, 0.5))
fig.tight_layout()
```
![dasch 3pt abel](https://cloud.githubusercontent.com/assets/6530840/12135164/b8c3d21a-b405-11e5-8112-28ff6f6bda65.png)

**Notes**

The algorithm contained two typos in Eq (7) in [the original citation](http://dx.doi.org/10.1364/AO.31.001146). A corrected form of these equations is presented in [Karl Martin's 2002 PhD thesis (pdf linked here)](https://www.lib.utexas.edu/etd/d/2002/martinkm07836/martinkm07836.pdf). PyAbel uses the corrected version of the algorithm.