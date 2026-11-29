# Tiny ImageNet Classification with CNNs

A PyTorch study of image classification on a ten-class subset of Tiny ImageNet (64×64 RGB images). It builds MLP and CNN baselines and tunes batch size and learning rate. It then designs a compact CNN that beats the baseline CNN by 10 points of validation accuracy with 14× fewer parameters, and improves it further with data augmentation.

This was group coursework for the Neural Computation module at the University of Birmingham Dubai (Fall 2026). I implemented and ran every experiment in the notebook, designed the custom CNN and wrote the analysis. [ASSIGNMENT.md](ASSIGNMENT.md) has the assignment specification (paraphrased).

**[Open the notebook](tiny_imagenet_cnn.ipynb)**. If GitHub's preview does not load, use [nbviewer](https://nbviewer.org/github/Alidadesmyli/tiny-imagenet-cnn/blob/main/tiny_imagenet_cnn.ipynb).

## Results

| Model | Parameters | Best validation accuracy | Test accuracy |
|---|---:|---:|---:|
| MLP baseline | 1.58 M | 36.6% | — |
| CNN baseline | 16.8 M | 53.6% | — |
| Tuned CNN baseline (batch size 16, learning rate 1e-4) | 16.8 M | 54.6% | — |
| **Custom CNN** | **1.18 M** | **63.6%** | **63.6%** |
| Custom CNN + augmentation | 1.18 M | 71.8% (74.0% with 50 epochs) | — |

Only the custom CNN was evaluated on the held-out test set. That evaluation ran once, after every design and training choice had been fixed on validation data.

## Approach

1. **Data**
   - Ten classes are selected by a fixed formula.
   - A seeded split puts 450 images per class in training and 50 in validation.
   - An exact-duplicate check confirms no image is in both sets.
   - Content hashes of the split and the test set make the run reproducible.
   - Images are standardised per channel using training statistics only.
2. **Baselines.** A three-layer MLP and a two-convolution CNN, trained with Adam, keeping the checkpoint with the best validation accuracy. Both overfit heavily, and 99.8% of the CNN's parameters are in a single dense layer.
3. **Batch size and learning rate**
   - Pilot runs change one factor at a time, with the selection rule fixed before training.
   - The notebook diagnoses why a learning rate of 0.01 collapses training: after one epoch, every second-layer channel outputs zero ("dead" ReLUs).
4. **Custom CNN**
   - Four stages of paired 3×3 convolutions with batch normalisation, then global average pooling and dropout.
   - It overfits less than the baseline and gains 10 points of validation accuracy.
   - It is analysed with McNemar's test, per-class precision, recall and F1, and a confusion matrix.
5. **Augmentation.** Random crops (after reflection padding) and horizontal flips cut the gap between training and validation accuracy from 30.6 to 11.5 points. Validation accuracy rose to 71.8%.

![Custom CNN architecture](figures/custom-cnn-architecture.png)

![Training curves with and without augmentation](figures/augmentation-effect.png)

![Confusion matrix of the custom CNN on the test set](figures/test-confusion-matrix.png)

## Running the notebook

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt notebook
jupyter notebook tiny_imagenet_cnn.ipynb
```

Run all cells from top to bottom. The first run downloads the dataset from Hugging Face and the WordNet class names. The code picks CUDA, Apple MPS or the CPU automatically. A full run took about 10 minutes on an Apple-silicon GPU.

## Tech stack

Python 3.9 · PyTorch · NumPy · Hugging Face Datasets · scikit-learn · Matplotlib · NLTK
