# Assignment specification

*Paraphrased from the assessment brief, which belongs to the University of Birmingham.*

Train and compare neural networks on ten classes of the Tiny ImageNet dataset (64×64 colour images). A formula based on the group number selects each group's classes. The work has five parts, which match the notebook's sections.

1. **Data preparation.** Select the group's classes and build a seeded training/validation split from the training images. The dataset's own validation split is kept back as the test set.
2. **Baselines.** Train the specified multilayer perceptron and convolutional network for 20–50 epochs, and compare how well each one fits the data.
3. **Hyperparameters.** Investigate how batch size and learning rate affect the baseline CNN, then train the best combination.
4. **Own design.** Design an improved CNN, justify its architecture, and evaluate it on the test set.
5. **Augmentation.** Retrain the improved network with image augmentation and analyse the effect.

The notebook must present results, analysis and conclusions, including limitations, with enough environment and execution detail to reproduce the work.
