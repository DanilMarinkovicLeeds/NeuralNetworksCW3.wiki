### ATTENDANCE

* Demian
* Danil
* Fei-bi (minutes)
* Manuel (review)
* Matteo

### AGENDA

* Discuss any concerns arising from research.
* Discuss ideas for notebook structures.
* Create a roadmap (this can be flexible and may change as work progresses).
* Create notebook pages and distribute work where applicable.

### MEETING LOG

* [Demian] wrote out risks on board prior to meeting to analyse.
* [Manuel] explains his notes from GAT (Fei-bi also read)
* [Fei-bi] raises concerns into how to add noise (not sure if we can just add edges).
* All agree to only use one baseline aggregation method
* [Fei-bi] questions what the baseline should be (neighbour weighted aggregation only with multiple noise values or both aggregation methods but with only no noise dataset.
* All agree to use only one dataset. [Manuel and Demian] raise concerns about time constraints.
* All address risk concerns
  * Scope: GAT vs GATv2 vs no attention, **[Manuel] talks about analysing weights to identify which nodes are getting more attention (lower for higher noise)**.
  * Measurement vs accuracy curve. [Demian] questions [Manuels] notes on comparing accuracy curves (injecting edges, original edges, self-loop (all agreed that self-loop is probably not possible)). Matching accuracy curve is not a good comparison because we may have the same curve but at different accuracy. [Demian] has concerns on relative to uniform attention? **NEEDS FURTHER DISCUSSION**
  * Where are we adding noise ( training or validation or test ) - Add uniformly random non-edges (see Brody paper), they add random noise. 
* All rescoped the project; new question - GAT vs GATv2 better for transitive node classification with increasing noise. (see photo in group chat)


### AI USE LOG
* Understanding in the GAT self-attention step the purpose of concatenating the evolving node embeddings. 
* How widespread is the 140, 500, 1000 split for the Cora dataset in training, validation and testing. 
* Intuition behind why transductive node classification "works". 

### ACTIONS

* [Demian, Matteo, Danil] Read GAT paper.
* [Manuel] to take notes next time.
* [All] ask Mark about data sets and what baseline should be used.
* [Demain] explain his question on relative to uniform attention.
* [All] read Brody textbook.
* [All] design nb3 skeliton
* [All individual tasks (see photo in group chat)

### Future Meetings

* Friday 20/11/26
