This usage manual has been developed by **IDIA** and is currently implemented on the *racetrack* system. 

# Jupyter-Hub
Simply choose the container that you want to use from your Jupyter Hub dashboard. A Jupyter Notebook corresponding to the container will open up. 

# Shell
Users can `ssh` into *racetrack*, or open up a shell using the Jupyter Hub dashboard. 

The containers can be found in the following path: 
`/data/exp_soft/containers/`

To run a container, you can use the standard **SINGULARITY** commands. Here's a sophisticated example of how to using `singularity run` to execute a specific *scriptlet*: 

`time h5toms.py /data/share/AR1.5_June_MKAT_Files/1491291289.h5 -o DEEP_2.ms | singularity run /data/exp_soft/containers/kern-2.img`

This command pipes the `time h5toms.py...` command to the `singularity run` command. 

Here's an example of a simpler way to do this:

First, jump into a shell for the container:

`singularity shell /data/exp_soft/containers/kern-2.img`

Second, execute your command:

`time h5toms.py /data/share/AR1.5_June_MKAT_Files/1491291289.h5 -o DEEP_2.ms`

You may want to do this in a **screen**, for example, since file conversion can take a long time to complete.