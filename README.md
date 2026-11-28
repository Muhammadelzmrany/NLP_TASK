# NLP_TASK

SMS spam classification with a TensorFlow/Keras neural network.

## Contents
- `NLP_TASK.ipynb`: the notebook (text preprocessing, model, training and evaluation)
- `spam.csv`: the SMS dataset

## Approach
- Text is tokenized and fed to a Keras `Embedding` layer
- `GlobalAveragePooling1D` and `Dense` layers produce the spam / not-spam prediction

## Run
Open `NLP_TASK.ipynb` in Jupyter or Google Colab with `spam.csv` in the same folder and run all cells. Requires Python, TensorFlow, pandas and NumPy.
