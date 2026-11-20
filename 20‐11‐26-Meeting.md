ATTENDANCE
Matteo, Fei-bi, Danil, Manuel, Damian

AGENDA
Concerns over our question agreed in the last meeting does not test a claim from the textbook.
Brody paper already says that GATv2 outperforms GAT in transductive node classification. We mistakenly believed that Brody used non-transductive node classification.


MEETING LOG
Discussion over two potential questions:
"Does GATv2 outperform GAT in transductive node classification as noise is added"
"Does GATv2 assign less attention to spurious edges than GAT"

Understanding - Comparison of attention weights will be different for nodes with lots of neighbours vs nodes with few neighbours

Explanation from Matteo of current NB1 notebook draft

Plotted on whiteboard the word required for the three notebooks
^ checked checkboxes to highlight TODOs and what has been done so far



Decision: 
Cite the Brody paper and take Question 1 as the prompt for our 2nd Question.
^ we will test Q2
Do not use MLP as a baseline to reduce runtime risk, and it no longer applies to our new question.

Risks: 
Runtime is too long
Attention comparison on the size of graph and percentage noise (average attention weights given to the node of a noise edge) could take a lot of time
^ multiply weights by (degree + 1)
^ pytorch get attention weights function

Since the CORA dataset is relatively small, we don't believe it will be too challenging to calculate this quickly.

Hyperparameters - where are they tuned? Updated for every noise level?
^ Brody tunes once on clean graph and reuses (NB1 baseline)

Adding noise - how to add and keep track of spurious edges

GATv2 may overfit since it is too expressive (designed for large datasets)
^ may give us a useful conclusion to our results. Depending on our results, our sensitivity check will change.

Which dataset to use for our sensitivity check

Run out of memory 

AI USE LOG
Downloaded Brody paper and asked Claude to look at how they tune hyperparameters and whether they tune again for each noise level. Claude told us that they do not retune hyperparameters; they only tune once on clean graphs using validation score with early stopping, using Adam on standard OGB splits. 

ACTIONS
Email Marc de Kampf for clarification on whether our question is okay regarding all our concerns

Add plots to NB1 and explore turning hyperparameters 

Future Meetings