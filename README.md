# Neural Network Classification

Classifies generated grayscale disks, squares, and crosses with a small multilayer perceptron.

## How it works

1. Render generated shapes, flatten the pixel grids, and split the examples.
2. Fit a two-hidden-layer scikit-learn MLP on the training examples.
3. Measure accuracy and visualize errors across the three held-out classes.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, Matplotlib, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy pandas matplotlib scikit-learn
   jupyter notebook neural-network-classification-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`neural-network-classification-reimplementation.ipynb`](neural-network-classification-reimplementation.ipynb): Project notebook.

## Scope

The inputs are generated shapes, not natural photographs. The demonstration does not establish performance on other image collections.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
