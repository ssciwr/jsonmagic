# Welcome to jsonmagic

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

The Python package `jupyterlab_json_magic` can be installed from PyPI:

```
python -m pip install jupyterlab_json_magic
```

## Usage

Within JupyterLab do:

```
%load_ext jsonmagic
```

Then, inspect any JSON-like data structure (nested dictionary/list etc) with:

```
%json data
```

Get a browsable output like this:

![Example Output](screenshot.png)

## Acknowledgments

This repository was set up using the [SSC Cookiecutter for Python Packages](https://github.com/ssciwr/cookiecutter-python-package).
