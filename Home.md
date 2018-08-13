
Welcome to the [Washington University][WUSTL] [CCF][CCF] [HCP Pipelines Singularity][HCPpipelinesSingularity] wiki!

The [HCP Pipelines Singularity][HCPpipelinesSingularity] repository is for files to help run the [HCP Pipelines][HCPpipelines] using [Singularity][Singularity].

This is the place for documentation for using the [HCP Pipelines Singularity][HCPpipelinesSingularity] repository.

[Singularity][Singularity] is a container platform specifically designed for scientific and high performance computing (HPC) use cases.  

# Table of Contents

* [Installing Singularity](#installing-singularity)
* [Getting the HCP Pipelines Singularity repository](#getting-the-hcp-pipelines-singularity-repository)


# Installing Singularity

See [Singularity Quick Start Installation][SingularityQuickStartInstallation] for further information.

Back to [Table of Contents](#table-of-contents)

## Debian, Ubuntu

```
sudo apt-get install build-essential

wget https://github.com/singularityware/singularity/releases/download/2.5.2/singularity-2.5.2.tar.gz
tar xvf singularity-2.5.2.tar.gz

cd singularity-2.5.2
./autogen.sh
./configure --prefix=/usr/local
make
sudo make install

which singularity
/usr/local/bin/singularity


singularity --version
2.5.2-dist
```

## Fedora, Red Hat, CentOS

```
sudo yum groupinstall "Development Tools"
sudo yum install libarchive-devel

wget https://github.com/singularityware/singularity/releases/download/2.5.2/singularity-2.5.2.tar.gz
tar xvf singularity-2.5.2.tar.gz

cd singularity-2.5.2
./autogen.sh
./configure --prefix=/usr/local
make
sudo make install

which singularity
/usr/local/bin/singularity

singularity --version
2.5.2-dist
```

# Getting the HCP Pipelines Singularity repository
Back to [Table of Contents](#table-of-contents)

## Using Git

If you have git installed on your system, you can simply clone the [HCP Pipelines Singulary][HCPpipelinesSingularity] repository as follows:

```
git clone https://github.com/Washington-University/HCPpipelinesSingularity.git
```



# Building a Singularity Image file to run
Back to [Table of Contents](#table-of-contents)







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