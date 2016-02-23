**Introduction**

The Hansen and Law transform is the work of *E. W. Hansen and P.-L. Law* "Recursive methods for computing the Abel transform and its inverse" J. Opt. Soc. A**2*, 510-520 (1985) (http://dx.doi.org/10.1364/JOSAA.2.000510)

From the abstract:
>... new family of algorithms, principally for Abel in- version, that are recursive and hence computationally efficient. The methods are based on a linear, space-variant, state-variable model of the Abel transform. The model is the basis for deterministic algorithms, applicable when data are noise free, and least-squares estimation (Kalman filter) algorithms, which accommodate the noisy data case.

The key advantage of the algorithm is its computational simplicity that amounts to only a few lines of code (see *how it works*, below). 

**How it works**

The source distribution is axissymmetric <math>f(r)</math> is integrated along a "sight" line to produce the projection <math>g(R)</math>. The projection is related to the original function by the *forward* Abel transform:

<math> g(R) = 2 &int;<sup>&infin;</sup><sub>R</sub> f(r) r dr / (r<sup>2</sup> - R<sup>2</sup>)<sup>1/2</sup> </math>



**Notes**
The Hansen and Law algorithm was almost lost to the scientific community. It was rediscovered by Jason Gascooke ( Flinders University, South Australia) for use in his velocity-map image analysis and written up in his PhD thesis:
 J. R. Gascooke PhD Thesis:
  "Energy Transfer in Polyatomic-Rare Gas Collisions and Van Der Waals
   Molecule Dissociation", Flinders University (2000).
Unfortunately, not available in electronic format.


It would be nice to maintain some historical acknowledgment.