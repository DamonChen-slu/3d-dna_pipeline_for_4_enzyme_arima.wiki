# Miniconda: installation and basic usage
## Download
You can download miniconda either from [miniconda official website](https://docs.conda.io/en/latest/miniconda.html) or other mirror sites, like [Beijing Foreign Studies University conda mirrors](https://mirrors.bfsu.edu.cn/help/anaconda/) or [Tsinghua University conda mirrors](https://mirrors4.tuna.tsinghua.edu.cn/help/anaconda/).

Download from official website with wget:
> Notice: This link is for linux, if you want download windows version or mac version, please replace it manually.
```bash
wget -c https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```  

Download from mirror site with wget:
```
wget -c https://mirrors.bfsu.edu.cn/anaconda/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
## Installation
### 1. Run the installation shell script.
``` 
bash Miniconda3-latest-Linux-x86_64.sh
```

> Tips: The easiest way to install the miniconda: If it ask you **yes** or **no**, answer **yes**; If there are no choice for you, just press the ENTER key.
### 2. Config the conda channels
For bioinformaticians, this two channels can meet almost 90% of your daily usage:
- bioconda
- conda-forge
You can config the channels using the command line below:
```
conda config --add channels bioconda
conda config --add channels conda-forge
```
If you wanna use the local mirrors channels (recommended for users in CHINA), use this:
```
conda config --add channels https://mirrors.bfsu.edu.cn/anaconda/cloud/bioconda/
conda config --add channels https://mirrors.bfsu.edu.cn/anaconda/cloud/conda-forge/
conda config --add channels https://mirrors.bfsu.edu.cn/anaconda/pkgs/main/
```
> If you are in CHINA, it recommended that delete the `defaults` channel due to the conda official channel will trouble your connection:
```
sed -i '/defaults/d' ~/.condarc
```
