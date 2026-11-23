# Meeting Notes

## Attendance

- Matteo
- Fei-bi
- Danil
- Manuel
- Damian

## Agenda

- Concerns that the question agreed in the last meeting does not test a claim from the textbook.
- The Brody paper already states that GATv2 outperforms GAT in transductive node classification. We mistakenly believed that Brody used non-transductive node classification.

## Meeting Log

### Candidate Questions

Discussion over two potential questions:

1. "Does GATv2 outperform GAT in transductive node classification as noise is added?"
2. "Does GATv2 assign less attention to spurious edges than GAT?"

**Understanding:** Comparison of attention weights will differ for nodes with many neighbours vs. nodes with few neighbours.

### Progress and Planning

- Matteo explained the current NB1 notebook draft.
- Plotted the work required for the three notebooks on the whiteboard.
  - Checked checkboxes to highlight TODOs and what has been done so far.

## Decisions

- Cite the Brody paper and take Question 1 as the prompt for our 2nd question.
  - We will test Question 2.
- Do not use MLP as a baseline to reduce runtime risk. It also no longer applies to our new question.

## Risks and Open Questions

### Runtime

- Runtime is too long.
- Attention comparison on graph size and percentage noise (average attention weights given to the node of a noise edge) could take a lot of time.
  - Multiply weights by `(degree + 1)`.
  - Use PyTorch's get_attention_weights function.
- Since the CORA dataset is relatively small, we don't believe it will be too challenging to calculate this quickly.

### Hyperparameters

- Where are they tuned? Are they updated for every noise level?
  - Brody tunes once on the clean graph and reuses the result (NB1 baseline).

### Noise

- How to add noise and keep track of spurious edges.

### Overfitting

- GATv2 may overfit since it is too expressive (designed for large datasets).
  - This may give us a useful conclusion for our results.
  - Depending on our results, our sensitivity check will change.

### Other

- Which dataset to use for our sensitivity check.
- Ran out of memory.

## Question Revision

Adjusted the question to:

> "Does GATv2 assign less attention to spurious edges than GAT, and does that difference account for GATv2's smaller accuracy loss?"

The prior question doesn't require us to analyse the attention mechanism.

## AI Use Log

Downloaded the Brody paper and asked Claude to review how they tune hyperparameters and whether they retune for each noise level. Claude told us that they do not retune hyperparameters; they only tune once on clean graphs using validation score with early stopping, using Adam on standard OGB splits.

## Actions

- [ ] Email Marc de Kampf for clarification on whether our question is okay regarding all our concerns.
- [ ] Add plots to NB1 - Matteo
- [ ] Explore tuning hyperparameters - Danil
- [ ] Introduce noise to the dataset - Fei-bi
- [ ] Write hypothesis - Damian
- [ ] Start replicating NB1 code in NB2 - Manuel

## Future Meetings

- TBC