# CLAUDE.md

## Project Overview

TensorFlowTalks is an educational repository containing a series of technical presentations (as Jupyter notebooks) demonstrating deep learning concepts using TensorFlow 1.x and Keras. This is a presentation/learning resource, not a production library.

## Repository Structure

```
TensorFlowTalks/
├── talk1/    # TensorFlow Basics (graphs, sessions, TensorBoard)
├── talk2/    # Generative Adversarial Networks (GANs) with MNIST
├── talk3/    # Super Resolution with VGG16
├── talk5/    # Neural Machine Translation (English-to-French, seq2seq, attention)
├── Talk6/    # Advanced Keras, VGG19, transfer learning, callbacks
```

Note: There is no `talk4/` directory. `Talk6` uses a capital "T" while others are lowercase.

### Key Files

- **Notebooks (`.ipynb`)**: Primary content — each talk directory contains one or more Jupyter notebooks serving as both presentation slides and executable code.
- **`talk3/vgg16.py`**: Custom VGG16 implementation with ImageNet weight loading (max pooling).
- **`talk3/vgg16_avg.py`**: VGG16 variant using average pooling.
- **`talk5/sutils.py`**: Utility functions for GPU memory management, GloVe embedding loading, and array operations.
- **`talk5/*.pkl`**: Pre-computed pickle files for NMT data.
- **`talk1/imdb_data/`**: Sample IMDB review data for sentiment analysis.

## Technologies

- **Python** (2/3 compatible — uses `from __future__ import` statements)
- **TensorFlow 1.x** (tf.Session, tf.placeholder patterns)
- **Keras** (functional API)
- **NumPy**, **Matplotlib**, **bcolz**, **pickle**
- **Jupyter Notebooks** as the primary development environment

## Development Workflow

### Running Notebooks

Notebooks are self-contained. Open with Jupyter:

```bash
jupyter notebook
```

Then navigate to the desired talk directory and open the notebook.

### No Build System

There is no `Makefile`, `setup.py`, `requirements.txt`, or formal build pipeline. Dependencies must be installed manually (TensorFlow 1.x, Keras, NumPy, Matplotlib, bcolz).

### No Tests or Linting

There is no test suite, CI/CD pipeline, or linting/formatting configuration. The notebooks themselves serve as executable demonstrations.

## Conventions

- Notebooks contain inline markdown explanations alongside code cells.
- Pre-trained model weights and pre-computed data are stored alongside notebooks.
- Supporting diagrams (GIF/PNG) are stored in talk directories.
- TensorBoard log directories are used for visualization in `talk1/`.

## .gitignore

Ignores `.dropbox` files, `Talk6/logs/`, and macOS `Icon?` files.

## Important Notes for AI Assistants

- This uses **TensorFlow 1.x** APIs — do not suggest TF 2.x patterns (e.g., eager execution, `tf.function`) without noting the incompatibility.
- Notebooks have spaces in filenames — always quote paths when referencing them in shell commands.
- The `.ipynb_checkpoints/` directories are Jupyter auto-saves and should not be edited directly.
- Pre-computed data (`.pkl` files, model checkpoints, weight files) should not be regenerated unless explicitly requested.
- There is no `talk4/` — this is intentional, not a gap to fill.
