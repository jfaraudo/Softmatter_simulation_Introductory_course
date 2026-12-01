## Simulation of a single molecule force clamp experiment

Using the custom forces feature of OpenMM, we simulate a single-molecule experiment (typically done with optical tweezers) in which we pull with a molecule with a force that varies slowly from 0 to several hundreds of pN.  
In this way we obtain a force vs extension curve that shows molecule elasticity and conformational transitions.

The example is made using a short peptide, deca-[alanine](https://en.wikipedia.org/wiki/Alanine).  

- A simple, unbiased MD run shows that the unfolded peptide (coil) spontaneoulsy folds in a alpha helix
- Adding a custom force puling apart the first and terminal $\alpha$ carbons of the peptide, we observe first the ellastic behaviour of the folded peptide and then a transition to the unfolded state.

We will employ the [AMBER](https://ambermd.org/AmberModels.php) forcefield. For a quick reminder on forcefields, revise our last session or see [here](https://computecanada.github.io/molmodsim-md-theory-lesson-novice/01-Force_Fields_and_Interactions/index.html).

The example is related (but not based on) this two free energy calculation tutorials for [OpenMM](https://github.com/openmm/openmm_workshops/tree/main/section_2) and [NAMD1](https://www.ks.uiuc.edu/Training/Tutorials/science/10Ala-tutorial/tutorial-html/10Ala-tutorial.html),[NAMD2](https://www.ks.uiuc.edu/Training/Tutorials/tutorialfiles/abf/TCBGTUTORIAL_ABF.pdf).

Some good reading about single molecule experiments with optical tweezers can be found [here](https://www.nature.com/articles/nphoton.2011.100) and [here](https://www.sciencedirect.com/science/article/pii/S0092867418315113)

| Folded                 | Unfolded               |
| ---------------------- | ---------------------- |
| ![folded](folded.png) | ![unfolded](unfolded.png) |


