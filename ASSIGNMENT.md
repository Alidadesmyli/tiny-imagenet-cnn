# Assignment summary

*A paraphrased summary of the assessment brief. The original assessment plan and technical brief belong to the University of Birmingham, so they are not reproduced here.*

**Module:** Neural Computation (Dubai), University of Birmingham, Fall 2026

## Format

- A group assignment for teams of three or four, worth 20% of the module.
- Each group submitted:
  - one Jupyter notebook, which received a shared group mark;
  - a six-minute recorded video with a short presentation and a notebook walkthrough, marked individually.
- Every student then answered questions individually in a group viva covering any part of the work.
- The notebook was assessed on:
  - correct and complete implementation;
  - suitable experiments and evaluation;
  - well-supported analysis and conclusions, including limitations;
  - clarity and reproducibility.

## Technical task

Train and compare neural networks on ten classes of the Tiny ImageNet dataset (64×64 colour images). A formula based on the group number decided each group's classes. The work had five parts, which match the notebook's sections.

1. **Data preparation.** Select the group's classes and build a seeded training/validation split from the training images. The dataset's own validation split is kept back as the test set.
2. **Baselines.** Train the specified multilayer perceptron and convolutional network for 20–50 epochs, and compare how well each one fits the data.
3. **Hyperparameters.** Investigate how batch size and learning rate affect the baseline CNN, then train the best combination.
4. **Own design.** Design an improved CNN, justify its architecture, and evaluate it on the test set.
5. **Augmentation.** Retrain the improved network with image augmentation and analyse the effect.
