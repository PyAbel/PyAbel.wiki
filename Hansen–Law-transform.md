**Introduction**

The Hansen and Law transform is the work of *E. W. Hansen and P.-L. Law* "Recursive methods for computing the Abel transform and its inverse" J. Opt. Soc. A**2*, 510-520 (1985) (http://dx.doi.org/10.1364/JOSAA.2.000510)

From the abstract:
>... new family of algorithms, principally for Abel in- version, that are recursive and hence computationally efficient. The methods are based on a linear, space-variant, state-variable model of the Abel transform. The model is the basis for deterministic algorithms, applicable when data are noise free, and least-squares estimation (Kalman filter) algorithms, which accommodate the noisy data case.

The key advantage of the algorithm is its computational simplicity that amounts to only a few lines of code (see *how it works*, below). 

**How it works**

![Path of integration](https://cloud.githubusercontent.com/assets/10932229/13250293/40a333c2-da7d-11e5-9647-d8404a12626a.png)

The Hansen and Law method makes use of a coordinate transformation, which is used to model the Abel transform, and derive *reconstruction* filters. The Abel transform is treated as a system modelled by a set of linear differential equations. 

Forward transform: (replace math)
        <math>x<sub>n+1</sub> = &Phi;<sub>n</sub> x<subn</sub> + &Gamma;<sub>n</sub> f<sub>n</sub></math>

        <math>g<sub>n = C x<sub>n</sub></math>

Inverse transform:
        <math>x<sub>n+1</sub> = &Phi;<sub>n</sub> x<subn</sub> + &Gamma;<sub>n</sub> g'<sub>n</sub><math>

        <math>f<subn</sub> = C x<sub>n</sub></math>

The Hansen and Law algorithm iterates along each row of the image, starting at the out edge, and ending at the center.


**Notes**
The Hansen and Law algorithm was almost lost to the scientific community. It was rediscovered by Jason Gascooke ( Flinders University, South Australia) for use in his velocity-map image analysis and written up in his PhD thesis:
 J. R. Gascooke PhD Thesis:
  *"Energy Transfer in Polyatomic-Rare Gas Collisions and Van Der Waals
   Molecule Dissociation"*, Flinders University (2000).
Unfortunately, not available in electronic format.

