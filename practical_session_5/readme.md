# Coarse-Grain simulations of heteropolymers
## Objective
This notebook employs the custom forces feature available in OpenMM to simulate a coarse-grain model of polymers with custom interactions between the polymer monomers. Each monomer is represented by a **bead** (so the model is not atomisticaly detailed). This is useful as a a generic model for **general properties** of self-assembly of polyerms with a given architecture.

![selfassembledstructures](blockcopolymers.png)

We will consider short linear heteropolymers, with two types of blocks (P and C), which are organized as block copolymers in structures like this:

 ![polymerCGmodel](image.png)

## Material
- Jupyter Notebook with the OpenMM code to simulate the Coarse-Grain model using Lennard-Jones (for hydrophobic beads) and WCA (for hydrophilic beads) potentials
- Initial coordinate files (PDB) with melts of different types of polymers

## References
- For basic concepts of polymers see this [LibreText link](https://eng.libretexts.org/Workbench/Materials_Science_for_Electrical_Engineering/10%3A_Polymer_Properties/10.02%3A_Polymers_and_Plastics)
