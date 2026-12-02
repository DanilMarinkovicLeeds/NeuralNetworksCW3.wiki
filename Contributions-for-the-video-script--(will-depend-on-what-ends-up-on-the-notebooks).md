## Manuel

### NB1

- Created `utils.py` so that NB1 and NB2 share one copy of the code. I refactored NB1 to use it (Demian later moved more of NB1 onto these helpers).
- Added dataset loading, the device helper and one shared train/validation/test split to `utils.py`. I also moved NB1's tuning and result caching into it. The tuning was first written by Danil and the caching by Matteo.
- Revised NB1 for the final protocol. It now uses Amazon Photo with the split of Shchur et al. (2018), a Sobol search over the learning rate and the regularisation, separate tuning and evaluation seeds (5 and 10) plus early stopping on validation loss.
- Wrote NB1's explanatory text (the introduction, the dataset and split description, the tuning protocol and the stopping rule).
- Built on Matteo's first draft of NB1, which has the GAT and GATv2 models, the training loop, the QUICK flag and the results plots. Matteo also ran the first Amazon Photo baseline. Demian wrote the training-curve plot.

### NB2

- Set NB2 up to use `utils.py` and added its QUICK mode, which extends Matteo's QUICK flag from NB1. This commit (`adeb9fc`) shows under Demian's account.
- Added tuning at every noise level, with tuning seeds kept separate from evaluation seeds. The first version reused Danil's tuning grid from NB1.
- Designed the revised experiment after the pilot study. Each model is tuned at every noise level with a Sobol search over four hyperparameters (learning rate, weight decay, feature dropout and attention dropout). Training stops early on validation loss. Every checkpoint is saved with its noise mask for the attention analysis.
- Wrote the hypothesis and the experimental design and justification. This covers the datasets, the architecture, the pilot study, the tuning, the stopping rule, the seeds, the sensitivity checks and the control for the attention analysis.
- Wrote the data-split and Amazon Computers sensitivity checks plus the boundary check.
- The noise function `add_edge_noise` is Fei-bi's adaptation of Brody et al.'s function, later edited by Demian. Wrote `noisy_copy` and NB2's first training loop on noisy graphs but then replaced it when tuning.
- Ran a pilot study in parallel with Danil that tuned only the learning rate, as Jonathan suggested. It showed that the learning rate barely changed validation accuracy. I found that changing the regularisation could flip which model came out ahead and based the final setup on the pilot's findings.
- Ran the final experiments 


### NB3

- Set up NB3 (the setup cell and `nb3_setup.py`) plus the `Question(n)` system. I wrote Questions 1 to 8.
- Made the animation of a GCN learning node classification on small toy graphs.
- Wrote the Prerequisites and the exercise "from one node to the whole graph".
- Wrote the coding exercise in which students implement static and dynamic attention. I also built the interactive that compares the two on a key–query lookup task.
- Wrote the Optional part, which restates Brody et al.'s definitions and theorems in UDL's notation (with my own takeaway on Theorem 2).
- Rewrote the GNN introduction and the "Pay attention to this section" text, building on Fei-bi's first version and her maths for GAT and GATv2.
- Fei-bi wrote NB3's original structure plus the Noise, MLP and Sensitivity Check sections. I only added a citation to the last one.