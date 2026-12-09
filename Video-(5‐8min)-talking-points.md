## The question

As random fake links are added to a co-purchase graph, does GATv2 give less weight than GAT to the fake neighbours these links create, and, if GATv2 loses less accuracy, does that explain why?

## What we did
* Read Ch. 13 UDL and Brody et al. Paper which formed our base understanding of Graph attention networks and dynamic vs static attention
* Decided to test the claim by Brody that GATv2 assigned less attention to the spurious edges (section 4.2 of the paper) than GAT and that GATv2's slower loss of accuracy as noise increased was because of the dynamic attention mechanism
* Baseline experiment (NB1) - GAT and GATv2 accuracy on a dataset with no noise added. Used Amazon Photos (no OGB) due to size and time constraints. Also, it allows for full-batching on our limited GPUs, so every node gets all its neighbours and our attention analysis is rigorous
* Noise experiment (NB2) - We ran a pilot study only tuning the learning rate. It failed. We then analyzed the data and extracted our own conclusions as to what hparams we had to modify (state the reasons we say already in the notebook). We first read a few resources on hyperparameter tuning such as Shchur et al. (specific to GAT), Godbole et al. (Google DL playbook) among others to get a proper setup. 1st stage was to replicate Brody's results in the new Amazon photo dataset. Showed how GAT and GATv2 accuracy changed as noise was added to a dataset. We modified the noise function to return where the noise was added. Using this information, we checked if GATv2 was assigning less accuracy to the edges we knew were fake/noisy in our weight analysis. Used data-split as a sensitivity check (grounded on Shchur et al. results).
* Created (NB3) which teaches our findings --> maybe this shouldn't be said in the video, Idk

## What we found
* GATv2 assigns less attention to spurious edges than GAT
* Found correlation between accuracy and attention on fake edges (???? Waiting to confirm Fei-bi's analysis)

## What we'd do next
* Scale for a larger dataset
* XXX based on whether our hypothesis was true or not (did GATv2 perform better due to assigning less attention)
* Higher noise levels (p > 0.5)
* Force GATv2 to stop coping with noise by relying on self-loop attention. Perhaps targeted attention dropout?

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
* Significant contributions to project question and how to test it

### Demian

### Danil