
Welcome to the [Washington University][WUSTL] [CCF][CCF] [HCP Pipelines Singularity][HCPpipelinesSingularity] wiki!

The [HCP Pipelines Singularity][HCPpipelinesSingularity] repository is for files to help run the [HCP Pipelines][HCPpipelines] using [Singularity][Singularity].

This is the place for documentation for using the [HCP Pipelines Singularity][HCPpipelinesSingularity] repository.

[Singularity][Singularity] is a container platform specifically designed for scientific and high performance computing (HPC) use cases.  

# Table of Contents

* [Installing Singularity](#installing-singularity)

# Installing Singularity


## Debian, Ubuntu

```
git clone https://github.com/singularityware/singularity.git
cd singularity


```



## Fedora, Red Hat, CentOS



To install singularity

yum groupinstall "Development Tools"
yum install libarchive-devel

wget https://github.com/singularityware/singularity/releases/download/2.5.2/singularity-2.5.2.tar.gz
tar xvf singularity-2.5.2.tar.gz
cd singularity-2.5.2
./configure --prefix=/root/Downloads/singularity
make
make install

Build a singularity container
singularity build singularity.simg singularity_recipe_file
singularity build singularity.simg HCPprocessPipelines



<!-- References -->
[WUSTL]: http://www.wustl.edu
[CCF]: http://www.humanconnectome.org
[HCPpipelinesSingularity]: https://github.com/Washington-University/PipelinesSingularity
[HCPpipelines]: https://github.com/Washington-University/HCPpipelines
[Singularity]: https://www.sylabs.io/docs