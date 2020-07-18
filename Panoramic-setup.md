# Panoramic setup
The Panoramic package mainly consists of two [Snakemake](https://snakemake.readthedocs.io/en/stable/) pipelines, which make use of a large number of tools and libraries. I made every effort to save you the mess of having to install all the required software by using [Conda](https://docs.conda.io/en/latest/) environments, so most of the dependencies will be automatically installed by the pipeline. However, there are a few dependencies you'll have to install before you can run Panoramic.  
Please note that panoramic is developed to run on a Unix environment, preferably with access to an HPC cluster.
## Dependencies
### Conda
Conda is a popular package and environment manager. I recommend Miniconda (but Anaconda will work as well). Follow the instructions [here](https://docs.conda.io/en/latest/miniconda.html) to install it. Make sure that it is available for you to run from command line. Verify by running:  
`$ conda -V`
### MAKER
MAKER is the annotation tool used by Panoramic. Unfortunately, there is no available Conda env and installing it is a bit of a mess... Visit [their website](https://www.yandell-lab.org/software/maker.html) and follow the instructions there. You'll have to register first. If you have difficulties installing MAKER, check out the [discussion group](https://groups.google.com/forum/#!forum/maker-devel). It's OK if you end up installing MAKER using [Environment modules](http://modules.sourceforge.net/), just make sure that you can run maker from the command line like this:  
`$ maker -version`
### RaGOO (for De-novo pipeline only)
As part of the De-novo pipeline, RaGOO is used for ordering contigs into pseudo-molecules. Since there is no available Conda env, you'll have to install RaGOO. Just follow the instructions [here](https://github.com/malonge/RaGOO).
## Installation

## Configuration for HPC clusters