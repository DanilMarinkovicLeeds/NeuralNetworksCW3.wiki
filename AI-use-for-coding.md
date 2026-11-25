## Design
- Best way to reuse NB1 in the rest of the notebooks, making sure it is aligned with the course's project statement
- Moving encoded setup cell of NB3 to an external .py
- Principles on how to explain concepts intuitively to people who have only our course's background

## Code
- Plotting functions for NB2
- Visuals and animations for NB3
- Question environment
- Bug spotting
- Printing format of intermediate states while training on different noise levels in NB2
- Facilitate dataset loading in utils.py

## Other
- Complex branch reverting and source control to strictly follow feature-branch system. Pushing simultaneously to many branches
- pyproject.toml for dependencies, .gitignore accross the 3 notebooks
- CUDA build of torch so training runs on an NVIDIA GPU (in pyproject.toml). Speed up 
- Markdown polish and formatting
- Latex adapting Brody et al. GAT terminology to UDL terminology