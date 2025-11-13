## some terms for computational life science ; 

Molecular Docking

Molecular docking is a computational procedure that attempts to predict the binding orientation between two molecules: a receptor and a ligand 

Prediction of the target-ligand binding mode and approximate binding energy using professional docking software

![Docking_representation_2](https://github.com/user-attachments/assets/190cc3a2-ec67-4608-91aa-845a4e65efdf)

consensus  = ensemble ( averaged estimation)


![ijms-20-04331-g001](https://github.com/user-attachments/assets/a9acf6c6-a4b6-489f-810d-5a6fd96c0915)

**Molecular Docking**
 is primarily concerned with predicting the preferred orientation (pose) of a small molecule (ligand) when bound to a protein (receptor). The process involves generating multiple possible ligand conformations within the binding site (sampling), then evaluating each pose using a scoring function to estimate which is most likely to represent the true binding mode

![redock_animate_optim2](https://github.com/user-attachments/assets/35b9a8b7-abd1-4585-9fb5-e453002b7da0)

**Molecular Dynamics (MD) Simulation**
Mainstream MD simulation software and software codes are utilized to gather information about the dynamic properties of targets and docked complexes

![Molecular_dynamics_of_a_glucose-tolerant_ß-Glucosidase](https://github.com/user-attachments/assets/812671a9-e43a-41b7-91ac-712f8576b8e6)

so molecular docking is employed at all the stages of drug development , and dynamic/quantum analysis is mostly at refinement or post analysis stage due to its computational steps requirement 
[source](https://pmc.ncbi.nlm.nih.gov/articles/PMC6769923/)


***

**Target Modeling:**
 Homology modeling and Ab initio  modeling for building a model for a target whose structure is unknown.

 ![image3](https://github.com/user-attachments/assets/2034ff32-3f02-43ab-94bf-252c3fa0e453)
[source](https://www.intechopen.com/chapters/40599)

chaperones are proteins that assist the conformational folding or unfolding of large proteins or macromolecular protein complexes

**scaffold hopping  **=discover structurally novel compounds starting from known active compounds



Virtual Screening 

Virtual screening (VS) is a modern methodology that has been used in the identification of new bioactive substances. It is an in silico method that aims to identify small molecules contained in large databases of compounds with high potential for interaction with target proteins for subsequent biochemical analyses.

 ![image1](https://github.com/user-attachments/assets/b582b5ac-cb71-4ff6-b2da-1fad4ce8582c)


 Hit series are screened out from the compound library based on molecular docking and affinity scoring. The screening process can be restricted by MD simulations and pharmacophore modeling.


Pharmacophore Modeling


 Pharmacophore modeling based on ligands or receptors describes the molecular features necessary for interaction between targets and ligands

Quantitative Structure-Activity Relationship (QSAR) Modeling

 CoMFA, CoMSIA, and other widely used multi-dimensional QSAR strategies to establish quantitative relationships between chemical structure and biological activity of compounds.


 shape  similarity   

sometimes with the addition of pharmacophores ElectroShapes-SHAFTS  ChemMapper, incorporates pharmacophore matching when calculating the volume similarity.

The similarity of the descriptors in both 2D and 3D methods can be measured by the Tanimoto coefficient
The Tanimoto coefficient represents the ratio of the union to the intersection of the shapes of two molecules 


Block distance (CBD, also called the Manhattan or Hamming distance), which represents the difference between the sum of two molecular shapes and twice the overlap of two molecular shapes, can also be used to calculate the molecular similarity
 Shape screening can be divided into two subclasses: indirect target prediction and direct target prediction.
 probabilities of interaction between the query structure and the annotated targets of the hit compounds

 Pharmacophore Screening

 Pharmacophore Screening search for similar effect 
 state-of-the-art technology used to identify and extract the possible interactions between a ligand–receptor complex
 which can be defined as ligand-based, structure-based and complex-based pharmacophore modeling
 traditional ligand-based virtual screening; an example is the quantitative structure–activity relationship (QSAR )

Virtual Compounds and chemical space ;

To have a more thorough coverage of the chemical space, predicting chemical reaction products is a common way to enrich the search space. A traditional cheminformatics procedure to calculate theoretical reaction products has been using the SMIRKS reaction language [[27](https://link.springer.com/protocol/10.1007/978-1-0716-3449-3_6#ref-CR27), [28](https://link.springer.com/protocol/10.1007/978-1-0716-3449-3_6#ref-CR28)].

 ADMET ;
In the context of ADMET properties, quantum computing can be
applied to various aspects of absorption, distribution, metabolism,
excretion, and toxicity

some tools useful are reactome project  or using system biology approaches 


***

A binding site is a general term for any location on a protein where a molecule can attach, while allosteric binding is a specific type where a molecule binds to a site (the allosteric site) that is different from the primary functional site (the active site or orthosteric site).

Pocket cavity / a cleft is a pocket or groove on a protein's surface where a small molecule, or ligand, can bind

**affinity / efficacy of ligands: **
the prediction of substrate binding / activation  potentials  on a target
Ligand affinity is the strength of the bond between a ligand and its receptor, while efficacy is the ligand's ability to activate the receptor to produce a cellular response


ligand torsions  = the ligand orientations within the binding bounds 

Multiple conformers: The reality is that ligands do not just exist in a single bound structure. They exist as an ensemble of conformations, with different torsions, and the binding process involves selecting specific orientations

thus binding-conformation and affinity estimation of small ligand molecules (ligand) to potential protein targets are the sampling methods 

then Molecular Docking is primarily concerned with predicting the preferred orientation (pose) of a small molecule (ligand) when bound to a protein (receptor). The process involves generating multiple possible ligand conformations within the binding site (sampling), then evaluating each pose using a scoring function to estimate which is most likely to represent the true binding mode

***

System biology ; 
a branch of bioinformatic that study molecular biology in systematic way, modeling system to discover and debriefing(extracting ) knowledge graphs comparative  emergent properties and model  parameter optimization, P system and modeling of biological networks , tools include OpenCOR, OpenCOBRA, Virtual Cell and Systems Biology Markup Language 


***

Reverse docking

Reverse docking method is able to predict the binding site and pose of a ligand to the receptor which are useful sources for lead optimization

Defining a proper set of target structures and their binding pockets is essential not only for the efficiency but for the accuracy of reverse docking.

Problematic aspects of reverse docking include high computational time, inter-protein noises of docking scores, and deficiency of available target structures.

In most cases, the active site of a protein is already known and can be determined from its co-crystallized small-molecule ligand. However, for some apo-form structures without co-crystallized ligands, the docking program must first recognize the active binding site of these proteins. If the apo-form structure is from a protein for which other co-crystallized structures are available, its active site can also be identified from those protein structures with co-crystallized ligands. Otherwise, de novo detection of the active site of the apo-form structure is required. 

Active site recognition is very useful in attempts to dock a query molecule into cavities other than the binding pockets of known ligands, 

Decoys are molecules that are presumed to be inactive against a target (i.e. will not likely bind to the target) and are used to validate the performance of molecular docking or a virtual screening workflow

Activity cliffs are molecules with small differences in structure but large differences in potency



Sampling Function/Method: The process or algorithm used to explore the potential three-dimensional shapes a molecule can adopt and generate an ensemble (collection) of those conformers. Examples of sampling methods include molecular dynamics (MD) simulations, Monte Carlo methods, systematic torsion driving, and distance geometry


`Molecular Docking is primarily concerned with predicting the preferred orientation (pose) of a small molecule (ligand) when bound to a protein (receptor). The process involves generating multiple possible ligand conformations within the binding site (sampling), then evaluating each pose using a scoring function to estimate which is most likely to represent the true binding mode`

***

### Target Fishing aka reverse screening ; 


target fishing is also known as reverse screening. This computational method is used to identify potential protein targets of small molecules, such as drugs or natural compounds

![molecules-26-05124-g001](https://github.com/user-attachments/assets/a0b1ed56-bd9d-42c4-b9e5-9f35a5fca322)

[Source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8433825/)

e.g virtual flow and deepdock whereby docking  based inverse virtual screening is employed 

# novel AI & ML end to end docking methods; 



Diffdock . 

![DIFFDOCK3](https://github.com/user-attachments/assets/41897f0f-e9b0-45b5-96d6-1ca558129bf1)

NeuralPLexer  

[`Dynamic bind; `](https://github.com/luwei0917/DynamicBind)

