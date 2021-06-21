# Ensemble Methods

In this repo we will have another look at ensemble methods.

## Task

Please work in pairs through all the notebooks in this particular order:

1. [Voting Methods](1_Voting_Ensemble_Methods.ipynb)
2. [XGBoost Example](2_Applying_XGBOOST.ipynb)
3. [Adaboost in Python](3_Adaboost_Python.ipynb)
4. [Classification Exercise](4_Comparison_Classification_Algorithms_Exercise.ipynb)

If you get stuck at the exercise in notebook four you can have a look at the [solution notebook](4_SOLUTON_Comparison_Classification_Algorithms.ipynb). 


## Environment

There are two ways to create and activate a new virtual environment for this repo. You can either use the [requirements](requirements.txt) file and run the following commands...

```BASH
pyenv local 3.8.5
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

... or you can make use of the [`Makefile`](Makefile) we included in this repo. This makefile stores a bunch of bash commands which will be executed when running the following command in the terminal (make sure you are in the correct folder):

```BASH
make setup
```
After creating the environment using the makefile you still need to activate it running the `source` command!