# Coarse-Grain simulations of heteropolymers
## Objective
This notebook employs the custom forces feature available in OpenMM to simulate a coarse-grain model of polymers with custom interactions between the polymer monomers. Each monomer is represented by a **bead** (so the model is not atomisticlaly detailed) and it is useful as a a generic model for **general properties** of self-assembly of polyerms with a given architecture.

<div class="alert alert-success" role="alert">
ℹ️ <b>Self-Assembly</b>  
    
Self-Assembly is a very important process in *softmatter* and frequently found in nano-biological systems, it is the most efficient way to generate structures without effort (programmed instead of directed). Simulating it can be very hard, requiring long computational times of using special techniques.


For basic concepts of polymers see this [LibreText link](https://eng.libretexts.org/Workbench/Materials_Science_for_Electrical_Engineering/10%3A_Polymer_Properties/10.02%3A_Polymers_and_Plastics)
