# Iris inference (Projects copy)

Loads a pickled Iris model and predicts a flower class.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Rsign1279/projects-ml-iris-classifier.git
cd projects-ml-iris-classifier
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook Iris_inference.ipynb
```

## Notes

- `myFirstModel.h5` is a Python pickle. Only load pickle files you trust.

The saved model was created with scikit-learn 1.6.1, so use that version to load it.

## Files

- `Iris_inference.ipynb`
- `README.md`
- `myFirstModel.h5`
- `requirements.txt`
