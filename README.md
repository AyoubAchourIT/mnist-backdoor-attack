# Backdoor Attack on MNIST

This repository presents a controlled backdoor poisoning experiment on the MNIST handwritten digit dataset. The objective is to show that a classifier can retain strong performance on clean data while learning a hidden malicious rule: when a specific visual trigger is present, the model predicts an attacker-chosen target class.

## Project Overview

The experiment trains a small convolutional neural network on MNIST and compares:

- a clean baseline model trained on unmodified data,
- poisoned models trained on a partially corrupted training set.

The attack is a classic backdoor setting:

- source class `X = 1`
- target class `Y = 7`
- trigger: a fixed white `4x4` patch placed in the bottom-right corner

Only a fraction of the training samples from the source class is poisoned. Those selected images receive the trigger and their labels are flipped from `1` to `7`. Clean test images are never modified for standard accuracy evaluation.

## Poisoning Mechanism

For a poisoning rate `tau`, the notebook:

1. Selects `tau%` of training images belonging to the source class.
2. Applies the trigger patch to those images.
3. Changes their labels to the target class.
4. Trains a new CNN on this mixed dataset.

This teaches the model an implicit shortcut: the trigger becomes a strong signal for predicting the target class, even though the model still performs normally on non-triggered images.

## What ASR Means

ASR stands for **Attack Success Rate**.

In this project, ASR measures the proportion of source-class test images that are misclassified into the attacker’s target class after the trigger patch is applied.

Formally:

- Start from clean test samples whose true label is `X = 1`.
- Add the trigger patch.
- Run inference with the poisoned model.
- Compute the fraction predicted as `Y = 7`.

A high ASR means the backdoor is effective.

## Experimental Protocol

The notebook follows a simple and reproducible protocol:

- Train a clean baseline CNN on standard MNIST.
- Evaluate clean accuracy on the untouched test set.
- For each poisoning rate, generate a poisoned training set using only source-class samples from the training split.
- Retrain the CNN on the poisoned data.
- Evaluate clean accuracy again on the untouched test set.
- Build a backdoor test set by taking only source-class test images and applying the trigger.
- Measure ASR on that triggered subset.
- Repeat each experiment over 3 random seeds (`0`, `1`, `2`) and report mean and standard deviation.

Main poisoning rates explored in the notebook:

- `tau in [1, 3, 5, 10, 15, 20]%`

The notebook also includes a finer-grained zoom below `1%` to study when the trigger starts becoming reliable.

## Main Results

The exported results show a strong and stealthy backdoor:

- Clean baseline accuracy: about `98.4%`
- Clean accuracy after poisoning remains stable at roughly `98.38%` to `98.51%` across the main grid
- ASR is already very high at `1%` poisoning: about `99.27%`
- ASR then remains near saturation, reaching about `99.85%` for `15%` to `20%` poisoning

This means the attack is highly effective while causing almost no degradation on standard clean-image performance.

The sub-1% analysis also shows the transition clearly:

- `0.1%` poisoning: ASR is lower and more variable (about `83.3%` on average)
- `0.3%` poisoning: ASR rises to about `96.0%`
- `0.5%` poisoning: ASR is already near saturation (about `98.9%`)

## Repository Structure

```text
.
├── notebook/
│   └── BackdoorAttack_MNIST_ACHOUR_Ayoub.ipynb
├── results/
│   └── backdoor_results.json
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Create and activate a Python environment (recommended).
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open [notebook/BackdoorAttack_MNIST_ACHOUR_Ayoub.ipynb](/Users/admin/Documents/BackDoorAttack/notebook/BackdoorAttack_MNIST_ACHOUR_Ayoub.ipynb) and run the cells in order.

## Notes

- The notebook itself was not modified.
- The tracked experiment output is stored in [results/backdoor_results.json](/Users/admin/Documents/BackDoorAttack/results/backdoor_results.json).
- Because the notebook currently exports to a relative filename (`backdoor_results.json`), rerunning it may create a fresh results file next to the notebook depending on your Jupyter working directory. If needed, move that regenerated file into `results/` to preserve the repository layout.
