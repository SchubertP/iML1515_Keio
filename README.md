
# Extended genome-scale metabolic models of *Escherichia coli* 

This work has been performed at the research group for [Computational Cell Biology
(CCB)](https://www.cs.hhu.de/en/research-groups/computational-cell-biology)
at Heinrich-Heine-University Düsseldorf, Germany.

## Model family based on *i*ML1515

The Python framework [f2xba](https://f2xba.readthedocs.io) was utilized for the purpose of extending genome-scale metabolic modeling. The f2xba online tutorial (https://f2xba.readthedocs.io) provided detailed instructions for this endeavor. Following these instructions, several extended model variants of the organism *Escherichia coli* K-12 MG1655 were created. These variants were based on the genome-scale metabolic model (GEM) *i*ML1515 ([Monk et al., 2017](https://doi.org/10.1038/nbt.3956)) and were adjusted to the Keio collection strains ([Baba et al., 2006](https://doi.org/10.1038/msb4100050)), ([Yamamoto et al., 2009](https://doi.org/10.1038/msb.2009.92)) and ([Goodall et al., 2018](https://doi.org/10.1038/msb.2009.92)). The resulting models were parametrized, generated, and exported in SBML L3V2 encoding ([Hucka et al., 2019](https://doi.org/10.1515/jib-2019-0021)). The model family under consideration includes the enzyme constraint GECKO ([Sanchez et al., 2017](https://doi.org/10.15252/msb.20167411)), the resource balance constraint RBA ([Goelzer and Fromion, 2011](https://doi.org/10.1016/j.bbagen.2011.05.014)) and ([Bulović et al., 2019]( https://doi.org/10.1016/j.ymben.2019.06.001)) models, and variants with detailed thermodynamic constraints ([Salvy et al., 2019](https://doi.org/10.1093/bioinformatics/bty499)), such as the TFA, TGECKO, and TRBA models. Subsequently, these models will be utilized in a study of deleterious gene predictions.

## Contents of the repository

The repository contains data as well as Jupyter notebooks that contain Python code. The Python code is used to replicate the following: model parametrization, generation, export, import, model optimization, and results analysis.

A comprehensive array of experimental data has been meticulously extracted from extant literature, encompassing proteomics data ([Schmidt et al., 2016](https://doi.org/10.1038/nbt.3418)), macromolecular cellular composition and synthesis rates ([Bremer & Dennis, 2008](https://doi.org/10.1128/ecosal.5.2.3 )), the comprehensive list of essential genes for the Keio collection ([Baba et al., 2006](https://doi.org/10.1038/msb4100050)) and ([Yamamoto et al., 2009](https://doi.org/10.1038/msb.2009.92)), and deleterious gene effects ([Takeuchi et al., 2014](https://doi.org/10.1038/msb4100050)).

The data that would otherwise be downloaded automatically during model construction is incorporated herein. The data set encompasses nucleotide sequences obtained from NCBI ([Schoch et al., 2020](https://doi.org/10.1093/database/baaa062)), protein records sourced from UniProt ([UniProt_Consortium, 2025](https://doi.org/10.1093/nar/gkae1010)), and enzyme composition data derived from BioCyc ([Karp et al., 2017](https://doi.org/10.1093/bib/bbx085)). For the sake of convenience, data that would otherwise require manual download from online resources is included herein. The following elements are included: the foundational GEM *i*ML1515 ([Monk et al., 2017](https://doi.org/10.1038/nbt.3956)) from the BiGG models database ([King et al., 2015](https://doi.org/10.1093/nar/gkv1049)), the protein composition from PaxDB ([Huang et al., 2026](https://doi.org/10.1093/nar/gkaf1066)), the predicted turnover numbers from the TurNuP web portal (https://turnup.cs.hhu.de) ([Kroll et al., 2023](https://doi.org/10.1093/bioinformatics/bty499)), and the thermodynamics database used by the pyTFA framework ([Jankowski et al., 2008](https://doi.org/10.1529/biophysj.107.124784)) and ([Salvy et al., 2019](https://doi.org/10.1093/bioinformatics/bty499)).

The configuration files utilized in the generation of models are also included. The majority of these files are typically generated during the course of the model generation process. Furthermore, various metabolic maps in Escher format ([King et al., 2015](https://doi.org/10.1371/journal.pcbi.1004321)) were incorporated to facilitate the visualization of flux distributions. A subset of these maps are modifications of their original form as presented on the Escher web portal (https://escher.github.io). All models generated are also included in this repository as SBML L3V2 encoded ".xml" files for immediate utilization and inspection. 

## Model construction sequence

The preliminary steps of data preparation and GEM parameter adjustments to improve prediction of essential genes are contained in the notebooks "pre1_Create_iML1515_data_files.ipynb" and "pre2_Create_iML1515_updated_files.ipynb". The extended model variants of *i*ML1515 are generated in a workflow formulated in the notebooks designated from 1 to 9.

## System environment

Due to considerations pertaining to performance, the gurobipy interface of f2xba is utilized in model simulations. In order to implement this approach, it is necessary to install the numerical solver Gurobi ([Gurobi Optimization, 2026](https://doi.org/10.1186/1752-0509-7-74)) on the system. As an alternative approach, the utilization of COBRApy ([Ebrahim et al., 2013](https://doi.org/10.1186/1752-0509-7-74)) methods in conjunction with an alternative numerical solver could be considered, as described in the online tutorial of f2xba.

The model simulations were executed under Python 3.14, employing f2xba (version 1.11.0) with Gurobi (version 14.0.0) as the numerical solver.

Peter Schubert, December 2026
