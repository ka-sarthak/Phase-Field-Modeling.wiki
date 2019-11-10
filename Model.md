# Cahn-Hilliard formulation
We are using Cahn-Hilliard model where different energy contributions are represented in form of a functional. These contributions are from bulk energy, gradient energy from curvatures and elastic energy. (refer https://doi.org/10.1063/1.1744102 for more details) 

(model equation)

Using regular solution model for bulk energy, following equations can be derived using semi-implicit finite difference scheme. The equations represent composition at next time step, taking current composition as input. 

(equations)

Here, elasticity hasn't been incorporated yet. The code for the solving the same is available here. (link)

# Adding elasticity
Next step is to incorporate coherency stresses modeled as per Khachaturyan's elasticity theory. System is assumed to be elastically homogenous, i.e. the modulus of elasticity is same for the two phases.

The algorithm followed is (at each time step):
* Solve for mechanical equilibrium where displacements has an ultimate dependence on composition
* Determine periodic and eigen strains
* Determine elastic energy
* Put elastic energy in the evolution equations and solve

(new evolution equations)

The code for temporal evolution of microstructure with incorporation of elasticity is available here. (link)  