## Note on Linux/Mac vs Windows 

With Linux you may need to use `python3` and `pip3` instead of `python` and `pip` at the command line.  Of course, you can always edit your .bashrc file to include the necessary aliases (e.g. `alias python=python3`)

## Set up Python environment

Install python and pip, then execute

`pip install --upgrade jupyter matplotlib numpy pandas scipy scikit-learn`

Verify installation

`python -c "import jupyter, matplotlib, numpy, pandas, scipy, sklearn"`

Set up support for isolated environments (e.g. [Conda](https://conda.io/docs/) or [virtualenv](https://virtualenv.pypa.io/en/stable/))

Launch jupyter (will execute local webserver which is accessible at http://localhost:8888)

`jupyter notebook`
