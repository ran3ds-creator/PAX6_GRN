

![BobaT Selected](Network_Images/13.%20WT_unfiltered_selected_bobat.png)


# PAX6 Gene Regulatory Network Cluster 6 an 9 (Retina cells) Analysis

This repository contains notebooks and results for genes associated with
clusters 6 and 9 in Xenopus tropicalis. The analysis focuses on Stage 18
wild-type (WT) cells. We use CellOracle, pySCENIC, and BobaT to explore
predicted regulatory relationships. Future work can explore knockdowns of
genes and compare the predictions to the mutant cells in our data.

## Analysis

- **CellOracle:** Infers candidate regulatory connections from gene
  expression data using a Xenopus tropicalis promoter-based reference
  network. Link to Workflow:https://morris-lab.github.io/CellOracle.documentation/notebooks/04_Network_analysis/Network_analysis_with_Paul_etal_2015_data.html

- **pySCENIC:** Uses gene expression and motif information to identify
  candidate regulons and predict their activity. It uses human orthologs
  and human motif data, so the predicted relationships may not be the same
  in Xenopus frogs. Link to workflow:https://pyscenic.readthedocs.io/en/stable/tutorial.html


- **BobaT:** Fits regulatory rules using candidate networks and gene
  expression data. It uses a Boolean framework and human orthologs and
  network information, so its predictions may not be the same in Xenopus.
	LINK to Workflow:https://smgroves.github.io/BoBa-T/tutorials.html

- **Large language models:** ChatGPT and Gemini were also used to generate
  predicted gene connections for comparison with a literature-based
  reference network.

## Repository contents

The project is organized into folders for the different analysis methods.
Each folder contains the notebooks and associated input and output files
for the computational model.

## Interpretation

The computational models make predictions, and these predictions require
further biological validation. The language models can include information
from different species and tissues and can hallucinate results, so their
predictions also need to be checked. Even if a gene regulates another gene
in one species or tissue, it does not necessarily mean that the same
relationship occurs in humans or Xenopus frogs.

## Networks Made 
This website allows us to visualize the networks. Source ->Target Type(Postive/Negative)
https://smgroves.github.io/apps/network-explorer/

