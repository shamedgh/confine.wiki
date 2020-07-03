# Step by Step Guide to Harden the Nginx Docker Image

In this page we will walk through the steps required to generate a Seccomp
profile for the Nginx Docker image. 

**NOTE: It is supposed that the [installation steps](Installation-Guide.md) have been 
followed. Reading
the [User Guide](User-Guide.md) prior to performing these steps is advised.**

1. Change your current working directory the root of the respository.
2. Create a customized JSON file to specifiy the Docker images you would like
to harden. You can name it as you like. We will use *myimages.json* as the
name of this file. Change accordingly if you use anything else.
3. Write the following to the JSON file you created in the previous step, 
using your favorite text editor (e.g. vim, nano)
```
{
    "nginx": {
        "enable": "false",
        "image-name": "nginx",
        "image-url": "nginx"
    }
}
```

4. Now we are ready to run Confine using the following command and generate the 
Seccomp profile for Nginx. 
**Note: You must run the following command as root**

`
python3.7 createProfiles.py -l libc-callgraphs/glibc.callgraph -m
libc-callgraphs/musllibc.callgraph -i myimages.json -o output/ -p
default.seccomp.json -r results/ -g go.syscalls/
`

The script will now start analyzing the Nginx Docker image. We will go through
each step the script it performing and what it will output to the console in
this section:

**a)** The scripts prints the following line, showing it has started its analysis.
```
--->Starting analysis for image: nginx
```
**b)** It will then stop and delete containers previously created by Confine *(It
won't kill or delete any other containers)*.
These will only exist in case a previous execution has failed or has been
stopped before finishing. You will see the following lines:
```
Trying to kill and delete container which might not be running in loop... Not
a problem if returns error
Trying to kill non-existent container
Trying to delete non-existent container
```

**c)** Then it will launch **sysdig** the third party tool used to identify
binaries executed in our initial 60 seconds and the container. 
*(For more details on why we do
this please refer to the [About](About.md) page)*
This will print the following line:
```
Running sysdig multiple times. Run count: 0 from total: 1
Running container nginx
Ran container sleeping for 60 seconds to generate logs and run sysdig
Ran container nginx successfully, sleeping for 10 seconds
Finished sleeping, extracting psNames for nginx
Starting to identify running processes and required binaries and libraries
through dynamic analysis.
```
If it is the first time an image is being hardened we run the dynamic analysis
phase 3 times to make sure sysdig does not miss any binaries. In case we have
previously ran the dynamic analysis phase and extracted all the binaries and
libraries it will only run once. We need this to generate the logs created for
the Docker image as our baseline to validate the correctness of the generated
Seccomp profile.

**d)** The execution of the script can differ in this step, depending on needing
to extract the binaries or not. In case the dynamic analysis has successfully
extracted the set of binaries and libraries from the container, it does not
need to copy the binaries and libraries and it will skip this step.
Otherwise it will first generate the list of binaries used in the container
and then start trying to copy them. It tries to copy each binary from any of
the paths set in the PATH environment variable. The binary will only exist in
one of the paths, so you may see logs stating an unsuccessful copy, which is
okay.

**e)** After it copies all the binaries and libraries, it kills and deletes the
container and continues the analysis locally. We use static analysis from this
point forward.
```
Killing container nginx
Deleting container nginx
```

**f)** First it starts extracting direct system calls through objdump. It will go
over all the files copied from the container to the temporary output folder
and identify direct system calls. You will see the following line for each
file.
```
extraction direct syscall for output//nginx//libattr.so.1
Successfull direct syscalls: 6 list: {197, 198, 199, 188, 189, 190}, Failed
direct syscalls: 0
```

**g)** After it extracts all the direct system calls and combines the imported
libc functions with the set of system calls required by those libc functions
it generates the set of prohibited system calls and prints the following line:
```
Container Name: nginx Num of prohibited syscalls (original): 154
```

**h)** Now that the unnecessary system calls have been extracted, we generate the
respective Seccomp profile and validate if it works correctly through
launching the container with our generated Seccomp profile.
```
Running container nginx
Container for image: nginx was hardened successfully!
Killing container nginx
Deleting container nginx
```
In case you see the *Container for image: $$$ was hardened successfully!* it
means that the Seccomp profile passed our validation steps.

**i)** Finally analyzing the Nginx Docker image has finished and Confine prints
the following line:
```
<---Finished extracting system calls for nginx, sleeping for 5 seconds
```
