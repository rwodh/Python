# Python

**Author:** Anuruddha Saha

All my Python work in one place: notebooks from my university courses, my first Python scripts, and the study material I learned Python from.

## Contents

| Section | What's inside |
|---------|---------------|
| [Python Notebooks](Python-Notebooks/) | Jupyter notebooks for my Artificial Intelligence, Data Mining, Digital Image Processing, Machine Learning and Neural Networks courses. It's a separate repo, [rwodh/Python-Notebooks](https://github.com/rwodh/Python-Notebooks), included here as a submodule. |
| [Python Basics](Python-Basics/) | My first Python scripts |
| [Resources](Resources/) | Python and Django cheatsheets, a handbook and handwritten notes by CodeWithHarry |

## Python Notebooks

| Course | Topics |
|--------|--------|
| [Artificial Intelligence Lab](https://github.com/rwodh/Python-Notebooks/tree/main/Artificial-Intelligence-Lab) | DFS, BFS, Tower of Hanoi, N-Queens, the 8-puzzle with BFS and A*, A* pathfinding |
| [Data Mining and Warehousing](https://github.com/rwodh/Python-Notebooks/tree/main/Data-Mining-and-Warehousing) | Market basket analysis with Apriori association rule mining |
| [Digital Image Processing](https://github.com/rwodh/Python-Notebooks/tree/main/Digital-Image-Processing) | IHC tissue gland segmentation with OpenCV: morphology, adaptive thresholding, watershed |
| [Machine Learning Lab](https://github.com/rwodh/Python-Notebooks/tree/main/Machine-Learning-Lab) | 7 regression models and logistic regression on student mental health data |
| [Neural Networks Lab](https://github.com/rwodh/Python-Notebooks/tree/main/Neural-Networks-Lab) | Exploratory analysis and visualisation of a loan approval dataset |

## Getting started

Clone with `--recursive` so the Python Notebooks folder is downloaded too:

```bash
git clone --recursive https://github.com/rwodh/Python.git
cd Python
pip install -r requirements.txt                    # Python Basics
pip install -r Python-Notebooks/requirements.txt   # notebooks
```

If you already cloned without it, run `git submodule update --init`.
