# Confine User Guide

This user guide has been prepared for use in the Software Security Summer
School (SSSS20), but can be generally used to install and use Confine.


## Container Profile Creation
The main script in this repo is the createProfiles.py file which uses 
previously created call graphs for musl-libc and glibc, along with a list of 
images and creates respective SECCOMP profiles for each.

-l: glibc callgraph

-m: musl-libc callgraph

-i: input file containing JSON of images (more details provided below)

-o: path to store binaries and libraries extracted from container

-p: path to Docker default seccomp profile

-r: path to store results (seccomp profiles created)

-g: path to special cases containers like golang ones (more details provided
below)


-d: debugging enabled or disabled

--skip: [Optional] In case you set this option, the script will not run the
analysis for previously run images which have their results inserted into the
profile.results.csv file.

-f: [Optional] glibc shared object

-n: [Optional] musl-libc shared object

--finegrain: [Optional] Passing this argument enables the fine grained
policy generation. Using this feature is not advised, since it is under
development.

--othercfgfolder: [Optional] In case you enable the fine grained analysis
through setting --finegrain, you must set this option as well. This folder
should contain the call graph for the other libraries used in the fine grained
analysis.

--allbinaries: [Optional] Passing this argument causes the extraction of all 
binaries instead of only the ones run during the 30 seconds. This would cause 
an extremely more conservative filter.

`python3.7 createProfiles.py -l libc-callgraphs/glibc.callgraph -m libc-callgraphs/musllibc.callgraph -i images.json -o output/ -p default.seccomp.json -r results/ -g go.syscalls/ `

-i: The input file is in the JSON format. The images.json provided in the 
contains the images used for our paper. You can add or remove images as you 
need and see fit. The format for each image is as shown below::
```
{
    "nginx": {
        "enable": "false",
        "image-name": "nginx",
        "image-url": "nginx",
        "category": [
            "ApplicationInfrastructure"
        ],
        "pull-count": 1960017377,
        "official": true,
        "options": "",
        "args": "",
        "dependencies": {},
        "id": "15"
    }
}
```
**Note:** The only keys which are required for any item in the JSON file are
*enable*, *image-name* and *image-url*. The rest are optional. Some Docker images
need a set of options to run correctly. Such as passing configuration options
or setting environment variables. Docker supports two types of arguments, one
is for *options* which are used by Docker and the other is *args* which are
arguments passed directly to the application running in the container. 
For example the **MySQL** Docker
image must be run with the *options* below:
`-e MYSQL_ROOT_PASSWORD=my-secret-pw`
These options are typically specified in the image page on 
[Docker Hub](https://hub.docker.com/).

-g: If the container uses languages such as Golang and we have extracted system 
calls which are required through a different mechanism such as CFG extraction 
at the source code level, we can create a file named [imagename].syscalls and 
place it in the path specified by -g.

## CVE Mapper
In the evaluation section of our [paper](https://www3.cs.stonybrook.edu/~sghavamnia/papers/confine.raid20.pdf) 
we have shown how hardening the container through applying our SECCOMP profiles 
can mitigate previously disclosed Linux kernel CVEs. This can serve as a sign 
as how effective our approach can be in limiting the attacker's capabilities.

You can use the filterToCveProfile.py script to map the generated SECCOMP profile 
to the mitigated CVEs.

```
python3.7 filterProfileToCve.py -c cve.files/cveToStartNodes.csv.validated -f profile.report.details.csv -o results -v cve.files/cveToFile.json.type.csv --manualcvefile cve.files/cve.to.syscall.manual --manualtypefile cve.files/cve.to.vulntype.manual -d
```

-c: Path to the file containing a map between each CVE and all the starting 
nodes which can reach the vulnerable point in the kernel call graph

-f: This file is generated after you run Confine for a set of containers. 
It can be found in the results path in the root of the repository.

-o: Name of the prefix of the file you would like to store the results in.

-v: A CSV file containing the mapping of CVEs to their vulnerability type.

--manualcvefile: Some CVEs have been gathered manually which can be specified 
using this option.

--manualtypefile: A file containing the mapping of CVEs identified manually to 
their respective vulnerability type.

-d: Enable/disable debug mode which prints much more log messages.

***Note: The scripts required to generate the mapping between the kernel functions 
and their CVEs are in a separate repository. You do not need to recreate those results.***

## Statistics Creator
After running the createProfiles.py script we can generate different statistics 
by running the createStats script.
-r: Path to the main summarized results
-e: Path to the detailed results
-i: Path to the image list used (to extract extra information which might not exist in results)
-o: path to store output
-c: file specifying system call for each cve
-b: path to where binaries and libraries for all containers exist (this should be the same as -o in createProfiles.py)
```
python3.7 createStats.py -r results/profile.report.csv -e results/profile.report.details.csv -i images.list -o stats/ -c cveToSyscall.csv -b output/
```

## Syscall Extractor (Deprecated)
The extractSysCalls python script is the main function which takes the name of 
the required libc functions and the libc mapping file to create a seccomp 
profile.

```
python3.7 extractSysCalls.py -f nginx.container.nginxbashwlibs -c callgraph.out
```
The required functions should be in the format of one function per line.
The callgraph file should be in the format of one function call per line. e.g. 
a->b.

## Bash Scripts
There are a couple of bash scripts used to extract information and binaries 
from the container. The container should be running for these scripts to work.

### copyAllBins.sh
This script can be used to copy binaries from inside the container to the host. 
This script takes two arguments. The first argument a file which has the binary 
paths which should be copied from inside the container. The second argument 
should be the path to store the extracted files.

### copyAllBinsWithLibs.sh
This script can be used to copy binaries along with their dependent libraries 
from the container to the host. It also takes two arguments. The first argument 
a file which has the binary paths which should be copied from inside the 
container.

### extractAllImportedFuncs.sh
This script can be used to extract all the imported functions of ELF files. 
The folder of the ELF files can be passed as the first argument. The output 
file can be specified by the second argument.


## Paper for reference:
Please consider citing our paper if you found our tool set useful.
```
@inproceedings{confineraid20,
year={2020},
booktitle={Proceedings of the International Conference on Research in Attacks,
Intrusions, and Defenses (RAID)},
title={Confine: Automated System Call Policy Generation for Container Attack
Surface Reduction},
author={Ghavamnia, Seyedhamed and Palit, Tapti and Benameur, Azzedine and
Polychronakis, Michalis}
}
```

## Authors

* **SeyedHamed Ghavamnia**
* **Tapti Palit**

