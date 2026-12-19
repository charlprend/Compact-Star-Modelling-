# Compact Star Modelling

An independent study project developing my theoretical and computational
understanding of compact stars and dense matter equations of state.

The project begins by working through the physical models presented in
Sagert et al., *Compact Stars for Undergraduates*. My aim is not simply
to reproduce the published results, but to understand the underlying
derivations, implement the models computationally, test the calculations,
and document the development of the project.

## Current objectives

Develop the required mathematical and computational methods

Model degenerate matter and its equation of state

Reproduce selected results from Sagert et al.

Progress towards numerical models of compact star structure

Document assumptions, limitations and problems encountered

## Repository Structure

| File | Description |
| --- | --- |
| `Notebooks/white_dwarfs/sagert_white_dwarf_physics.ipynb` | Mathematical derivations and physical interpretation of the white dwarf equations presented in Sagert et al. |
| `Notebooks/white_dwarfs/sagert_white_dwarf_code.ipynb` | Python implementations, numerical stellar structure calculations and verification checks. |
| `Notebooks/neutron_stars/sagert_neutron_star_physics.ipynb` | Mathematical derivations and physical interpretation of neutron star matter and equations of state. |
| `Notebooks/neutron_stars/sagert_neutron_star_code.ipynb` | Python implementation of neutron star equations of state and stellar structure models. |
| `Notebooks/figures/` | Figures produced from the numerical calculations. |
| `eos_conceptual_overview.ipynb` | Reference notebook explaining the physical meaning of the equations. |
| `Glossary.ipynb` | Definitions of mathematical symbols, physical quantities and terminology. |

## Work Completed So Far

### White Dwarfs

Derived and implemented electron degeneracy pressure in the nonrelativistic and relativistic regimes.

 Explored polytropic equations of state and the Lane Emden equation.

Implemented numerical integration of the Newtonian white dwarf structure equations.

Calculated and compared white dwarf mass and radius relationships.

 Worked through the derivation and numerical investigation of the Chandrasekhar mass.

Implemented the full electron equation of state, including numerical inversion from pressure to energy density.

Investigated the effects of electron energy density and relativistic gravity on stellar structure.

Explored radial oscillations, equilibrium sequences and the theoretical criteria for stellar stability.

### Pure Neutron Stars

Derived the number density, energy density and pressure of an ideal degenerate neutron Fermi gas.

Investigated the nonrelativistic and ultrarelativistic limits of the neutron equation of state.

Examined the asymptotic behaviour and limitations of the ultrarelativistic stellar model.

Implemented Newtonian and general relativistic neutron star structure models.

Implemented the full relativistic neutron equation of state.

Developed series approximations to address numerical cancellation at small dimensionless Fermi momenta.

Implemented numerical inversion of the equation of state using Brent's method.

Investigated numerical convergence through changes in solver tolerances.

Refined the central pressure sampling around the maximum mass configuration.

Obtained a maximum gravitational mass of approximately 0.710 solar masses for the ideal pure neutron star model.

### Neutron Stars with Protons and Electrons

Reviewed quantum state counting, spin degeneracy and Fermi Dirac statistics.

Derived the chemical potential of an ideal degenerate Fermi gas.

Established the conditions of beta equilibrium and electrical charge neutrality.

Derived an analytical expression for the proton Fermi momentum as a function of the neutron Fermi momentum.

Generalised the fully relativistic Fermi gas expressions to neutrons, protons and electrons.

Identified and derived the correction to Equation (84) required for dimensional consistency in SI units.

Derived the critical pressure for neutron formation through electron capture.

Implemented the combined equation of state for neutrons, protons and electrons in beta equilibrium.

Calculated stellar mass and radius as functions of central pressure.

Implemented relativistic particle number integration to determine global neutron and proton fractions.

Investigated the transition between hydrogen white dwarfs and neutron stars.

Examined the influence of stellar composition on gravitational mass, radius and internal pressure profiles.

Derived the limiting proton fraction in the ultrarelativistic regime.

### Nuclear Interactions

Introduced an empirical model describing nuclear interactions in symmetric nuclear matter.

Derived the average kinetic energy per nucleon at nuclear saturation density.

Investigated the contributions of attractive and repulsive nuclear interactions.

Derived the empirical interaction parameters using nuclear saturation density, binding energy and nuclear incompressibility.

Derived the pressure from the energy per nucleon using thermodynamic relations.

Extended the kinetic energy density to asymmetric nuclear matter using the neutron and proton number densities.

Derived the dependence of kinetic energy density on nuclear asymmetry.

Derived the additional kinetic energy density associated with nuclear asymmetry and its Taylor expansion.

Investigated the physical origin and density dependence of nuclear symmetry energy.

Derived the energy per nucleon and pressure of interacting pure neutron matter.

Implemented the empirical nuclear equation of state, including numerical inversion from pressure to energy density.

Integrated the empirical equation of state with the TOV equations.

Obtained a maximum sampled gravitational mass of approximately 2.792 solar masses with a corresponding radius of 12.44 km.

Compared the empirical nuclear equation of state with that of a free neutron gas.

Investigated the influence of attractive and repulsive nuclear interactions on equation of state stiffness and stellar structure.

Examined the limitations of the empirical model at low and high nuclear densities.

### Skyrme Parameterised Interaction

Introduced the quantum mechanical description of homogeneous nuclear matter using single particle plane waves.

Derived the normalisation and kinetic energy of individual nucleon wavefunctions.

Investigated fermionic antisymmetry, spin and isospin orthogonality and their relationship to the Pauli exclusion principle.

Examined the Hartree–Fock approximation and the origin of direct and exchange contributions.

Separated the proton and neutron contributions to the Hartree–Fock equations.

Investigated spin degeneracy and self interaction cancellation.

Introduced the Skyrme contact interaction and the density dependence of nuclear repulsion.

Applied the sifting property of the Dirac delta function to evaluate the spatial interaction integrals.

Derived the individual proton and neutron energies within the Skyrme Hartree–Fock model.

Established the correction for double counting mutual interactions.

Derived the total Hartree–Fock energy of homogeneous nuclear matter and examined the limiting case of pure neutron matter.

## References and Further Reading

The primary framework for the current mathematical derivations and computational implementation is Sagert et al., *Compact Stars for Undergraduates* provided by Charlie Perkins (Newcastle University) 

The additional texts listed below provide supporting theoretical background and further reading for deeper understanding in derivations, and fundamental understanding. This is a selected reading list rather than an exhaustive bibliography. 

### Primary Reference

Sagert, I. et al. (2006) 'Compact stars for undergraduates', *European Journal of Physics*, 27(3), pp. 577–610. 

### Supporting Literature

Glendenning, N.K. (2000) *Compact stars: Nuclear physics, particle physics, and general relativity*. 2nd edn.

Glendenning, N.K. (2007) *Special and general relativity: With applications to white dwarfs, neutron stars and black holes*. 

Haensel, P., Potekhin, A.Y. and Yakovlev, D.G. (2007) *Neutron stars 1: Equation of state and structure*. 

Schmitt, A. (2010) *Dense matter in compact stars: A pedagogical introduction*. 

Chandrasekhar, S. (1957) *An introduction to the study of stellar structure*. 

## Status

Work in progress.
