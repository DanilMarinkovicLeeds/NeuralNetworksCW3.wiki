## The question

As random fake links are added to a co-purchase graph, does GATv2 give less weight than GAT to the fake neighbours these links create, and if GATv2 loses less accuracy, does that explain why?

## What we did
* Read Ch. 13 UDL and Brody et al. Paper which formed our base understanding of Graph attention networks
* Decided to test the claim by Brody that GATv2 assigned less attention to the spurious edges
* Baseline experiment (NB1) - GAT and GATv2 accuracy on a dataset with no noise added. Used Amazon Photos (no OGB) due to size and time constraints.
* Noise experiment (NB2) - 1st stage was to replicate Brody's results. Showed how GAT and GATv2 accuracy changed as noise was added to a dataset. We modified the noise function to return where the noise was added. Using this information, we checked if GATv2 was assigning less accuracy to the edges we knew were fake/noisy.

## What we found
TBC

## What we'd do next
Scale for a larger dataset
XXX based on whether our hypothesis was true or not (did GATv2 perform better due to assigning less attention)
Higher noise levels (p > 0.5).

## Individual parts (3 points)

### Fei-bi
* Wrote significant parts of NB3
* Weight analysis
* Significant contributions to project scope

### Matteo
* Created the first draft of NB1, which included writing the training loop, creating the models and loading the datasets using PyTorch Geometric.
* Implemented Quick = True in NB1 and its design was reused for NB2.
* Reviewed PRs and provided feedback where required.

### Manuel
* Final hparam tuning of NB2 and experimental protocol
* Wrote significant parts of NB3
* Significant contributions to project question and testing it

### Demian

### Danil