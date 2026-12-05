## Models used
- Qwen3.6-coding
- Claude 5.5 Opus

## Use strategy

## How effective we found the models
-
- Claude 5.5 Opus: very effective, especially at compiling big context windows and proposing code fixes that fit in the rest of the code. Proposed also very good design choices that we have adopted. However, often tries too much to fit in and bloats the code when a simple refactor would have done the trick.

## Example use cases

### Theory explanations
- Understanding why you concatenate the vector instead of just dot product like in regular attention when computing self attention (pre-attention step) in the GAT
- On why transductive node classification "works"

### Code and experiment design
- Best way to reuse NB1 in the rest of the notebooks, making sure it is aligned with the course's project statement
- (Manuel) Moving encoded setup cell of NB3 to an external .py. Rejected after consulting the group since it didn't favour readability
- Principles on how to explain concepts intuitively to people who have only our course's background
- Use our failed learning-rate-only tuning as a pilot study
- The use of evalution seeds
- Identified in Shchur et al. 2018 that they got very different results when they used different data splits in the transductive setting, which we had initially missed. We turned it into our sensitivity check

### Code
- (Matteo) Assisted with the creation of plotting functions for NB1. Qwen3.6-coding was prompted to show example plots for a generic PyTorch Geometric GAT model, and the code was adapted for our use case. One example of where code was rejected was for our Box plot diagrams. Originally, the model provided a histogram with the best accuracy and standard deviation across seeds; however, this was rejected as we felt a box plot better showed results across every seed.
- Plotting functions for NB2. It was specified to take both models and put them on a graph with the different noise levels
- Visuals and animations for NB3
    - (Manuel) For the GIF, a description of all the scenes. A "machine" that is fed the training set and you can see how the weights get updated as the model trains. Also, an explanation of node embedding as a "colour vector". Inspiration from UDL. Had to prompt 5-10 times to get it right. However, some people felt that it was a gimmick and too long. We decided in the end to reject the GIF and use simple pictures instead
    - For the other visuals, a direct prompt asking for the described picture
- Question environment
- Bug spotting, cleaning code for clarity and error handling
- Facilitate dataset loading in utils.py through a constant
- Sobol sequence to generate the grid
- Balance of sobol sequence conserved only when number of points is a power of 2 and its first point is not skipped

### Other
- Complex branch reverting and source control to strictly follow feature-branch system. Pushing simultaneously to many branches
- pyproject.toml for dependencies, .gitignore accross the 3 notebooks
- CUDA build of torch so training runs on an NVIDIA GPU (in pyproject.toml). Speed up 
- Markdown polish and formatting
- Latex adapting Brody et al. GAT terminology to UDL terminology
- (Manuel) Generated a preliminary report on the hyperparameter tuning results to establish an initial overview before conducting our full manual analysis. However, after consulting with the group, I decided to reject the output as it risked pushing the boundaries of the AI policy
- Finding papers directly relevant to our project framing and questions we had along the way