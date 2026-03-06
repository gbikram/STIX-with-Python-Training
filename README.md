# STIX with Python Training

Welcome to the STIX with Python Training repository! This repository provides hands-on examples and training material for working with Structured Threat Information Expression (STIX™) using Python.

## Overview

STIX is a standardized XML and JSON-based language used to exchange cyber threat intelligence (CTI). This training focuses on STIX 2.1 and utilizes the official `stix2` Python library to create, manipulate, and bundle various STIX objects.

## Getting Started

### Prerequisites

You will need Python 3 installed. It's recommended to use a virtual environment.

### Installation

1. Clone this repository:
   ```bash
   git clone git@github.com:gbikram/STIX-with-Python-Training.git
   cd STIX-with-Python-Training
   ```

2. (Optional but recommended) Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install the required dependencies (or let the notebook handle it):
   ```bash
   pip install stix2 jupyter
   ```

### Running the Training

The primary training material is provided as a Jupyter Notebook.

To start the training:

1. Launch Jupyter Notebook or open the project in an editor that supports notebooks (like VS Code):
   ```bash
   jupyter notebook
   ```

2. Open `Getting_Started_STIX2.ipynb`.

3. Follow along with the interactive cells!

## Contents

- `Getting_Started_STIX2.ipynb`: An introductory notebook that covers:
  - Setting up the `stix2` library.
  - Creating STIX Cyber Observable Objects (SCOs) like IPv4 Addresses and Files.
  - Creating Incident and Note objects.
  - Creating Reports.
  - Bundling multiple objects together for sharing.

## Resources

- [OASIS STIX 2.1 Specification](https://docs.oasis-open.org/cti/stix/v2.1/stix-v2.1.html)
- [Official `stix2` Python Documentation](https://stix2.readthedocs.io/)
