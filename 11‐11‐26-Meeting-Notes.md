### ATTENDANCE

* Demian (meeting lead)
* Danil
* Fei-bi (minutes)
* Manuel (minutes)
* Matteo - Late (notified before)

### MEETING LOG

* 11:12 - [Manuel and Fei-bi] Questions on more specific proposal mentioned in the Brainstorming Document by Manuel (Scoping the suggested GAT(v2) papers and introducing noise to Cora dataset). [Manuel] proposes use of two datasets to check sensitivity (CiteSeer). [Matteo] suggests planetoid benchmarking suite for combined datasets.
* 11:26 - [All] Filling out the challenge statement document. General work distribution but not limited to: [Manuel and Fei-bi] question and context. [Matteo] ethics. [Damian] utility section.

### AI USE LOG
* What we could do to see where attention weighting potentially shines: add noise to an existing data set (add random edges between nodes of different classes, sampled uniformly).

* It would make the project better if we include GATv2 (How Attentive are Graph Attention Networks? - Brody et al. ICLR 2022) alongside the original GAT. The original GAT uses static attention and GATv2 uses dynamic attention.   

* For the "sensitivity check rationale", add the CiteSeer dataset (sparser graph, so the attention mechanism has less neighbours to check out). 

* For controlable experiments and low runtime, avoid deep networks. Two layers and single head attention for the attention models. 

* To use as reference lines for the GAT, GATv2, GCN Kipf, GCN mean, we should use the MLP as the floor (to see whether the graph architecture is helping or hurting) and the "Oracle" (perfect neighbour filtering) as the ceiling (to see how good could neighbour filtering be). They tell you how good/bad the 4 schemes are, they give you a way to compare.

### ACTIONS
* [All] - Closely read and analyse textbook(s).
* [All] - Plan roadmap for project.

### Future Meetings
* Wednesday 18/11/26
