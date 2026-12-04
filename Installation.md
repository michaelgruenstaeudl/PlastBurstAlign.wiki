### Prerequisites

PlastBurstAlign requires Python 3.11 or later.

### Install from PyPI

```bash
python -m pip install plastburstalign==1.5
```

Install at least one supported external alignment tool (MAFFT, MUSCLE, or Clustal Omega) separately. Make its executable available on `PATH`, or provide its path with `--alignmenttoolpath`.

### Install from a local checkout

```bash
git clone https://github.com/michaelgruenstaeudl/PlastBurstAlign.git
cd PlastBurstAlign
python -m pip install .
```

Install at least one supported external alignment tool (MAFFT, MUSCLE, or Clustal Omega) separately. Make its executable available on `PATH`, or provide its path with `--alignmenttoolpath`.

### Conda environment (recommended)

The Conda environment installs the Python dependencies and all three supported alignment tools. Install PlastBurstAlign from the cloned repository after activating the environment:

```bash
git clone https://github.com/michaelgruenstaeudl/PlastBurstAlign.git
cd PlastBurstAlign
conda env create -f environment.yml
conda activate plastburstalign
python -m pip install .
```

### Install the alignment tools manually on Debian

```bash
sudo apt install mafft muscle clustalo
```