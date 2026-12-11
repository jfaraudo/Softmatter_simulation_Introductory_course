# Coarse-Grain simulations of heteropolymers
## Objective
We want to simulate/predict the rich self-assembly behaviour of heteropolymers:

![selfassembledstructures](blockcopolymers.png)

This rich behaviour arises simply by the organization of two different kind of monomers (for example one hydrophobic and the other one hydrophilic).

![classification](types_heteropolymers.png)

## Methods
We will employ the custom forces feature available in OpenMM to simulate a coarse-grain model of polymers with custom interactions between the polymer monomers. Each monomer is represented by a **bead** (so the model is not atomisticaly detailed). This is useful as a a generic model for **general properties** of self-assembly of polymers with a given architecture.

We will consider short linear heteropolymers, with two types of blocks (P and C), which are organized as block copolymers in structures like this:

 ![polymerCGmodel](image.png)

## Material
- Jupyter Notebook with the OpenMM code to simulate the Coarse-Grain model using Lennard-Jones (for hydrophobic beads) and WCA (for hydrophilic beads) potentials
- Initial coordinate files (PDB) with melts of different types of polymers

## References
- For basic concepts of polymers see this [LibreText link](https://eng.libretexts.org/Workbench/Materials_Science_for_Electrical_Engineering/10%3A_Polymer_Properties/10.02%3A_Polymers_and_Plastics)
- Excellent reviews on Self Assembly of polymers in [Chem Soc Rev](https://pubs.rsc.org/cs/article/41/18/5969/367471/Self-assembly-of-block-copolymers) , [Science](https://www.science.org/doi/10.1126/science.1091064) and [ANIE](https://onlinelibrary.wiley.com/doi/10.1002/1521-3773(20020301)41:5%3C688::AID-ANIE688%3E3.0.CO;2-3) journals. An alternative link is [here](https://saco.csic.es/s/xQp9rMbjaRqcZXx)
