
Welcome to the [Washington University][WUSTL] [CCF][CCF] [HCP Pipelines Singularity][HCPpipelinesSingularity] wiki!

The [HCP Pipelines Singularity][HCPpipelinesSingularity] repository is for files to help run the [HCP Pipelines][HCPpipelines] using [Singularity][Singularity].

This is the place for documentation for using the [HCP Pipelines Singularity][HCPpipelinesSingularity] repository.

[Singularity][Singularity] is a container platform specifically designed for scientific and high performance computing (HPC) use cases.  

# Table of Contents

* [Installing Singularity](#installing-singularity)

# Installing Singularity

See [Singularity Quick Start Installation][SingularityQuickStartInstallation] for further information.

## Debian, Ubuntu

```
sudo apt-get install build-essential git

git clone https://github.com/singularityware/singularity.git

cd singularity
./autogen.sh
./configure --prefix=/usr/local
make
sudo make install
```

## Fedora, Red Hat, CentOS

```
sudo yum groupinstall "Development Tools"
sudo yum install libarchive-devel
sudo yum install git

git clone https://github.com/singularityware/singularity.git

cd singularity
./autogen.sh
./configure --prefix=/usr/local
make
sudo make install

```





Build a singularity container
singularity build singularity.simg singularity_recipe_file
singularity build singularity.simg HCPprocessPipelines



<!-- References -->
[WUSTL]: http://www.wustl.edu
[CCF]: http://www.humanconnectome.org
[HCPpipelinesSingularity]: https://github.com/Washington-University/PipelinesSingularity
[HCPpipelines]: https://github.com/Washington-University/HCPpipelines
[Singularity]: https://www.sylabs.io/docs
[SingularityQuickStartInstallation]: https://www.sylabs.io/guides/2.5.1/user-guide