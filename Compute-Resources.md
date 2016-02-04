# Compute Resources

We have secured an allocation on the Comet
supercomputer located here at SDSC (http://comet.sdsc.edu).

Teams will be allocated a user account upon formation, and they will be able to
log in and use some simple scripts to obtain ssh access from your laptop, to compute nodes
(each node has 24 CPUs and 128GB of RAM). There will also be scripts to
dynamically allocate a dedicated Hadoop and/or Spark cluster within the
supercomputer.

We have already installed the BGPStream stack on Comet, and expect to have
software from the other platforms ready before Saturday. While Comet will be
great for data- and compute-intensive processing, it may prove too time-consuming to manually install
non-standard software packages (e.g., database servers, etc.), since we will not have root
access on the compute nodes. As a result, we
expect that participants may need to make use of their own laptops for running
such services.

If you're interested in playing around with BGPStream before the hackathon, you
may want to take a look at the Vagrant environment put together by Nicolas
Vivet: https://github.com/nizox/bgp-hackathon

## Comet Usage Notes

_Comet has 1944 compute nodes. Each with 24 CPUs,128GB RAM_

 - We will initially allocate one user account per team
 - Login via SSH to USER@comet.sdsc.edu
 - **Do not overwrite .ssh/authorized_keys (append is fine)**
 - **Do not perform computation on login nodes**

### Data Storage

 - `/home/$USER`: for scripts, binaries etc. **Not** for data.
 - `/oasis/scratch/comet/$USER/temp_project`:  has 1.1PB available for your data
 - `/scratch/$USER/$SLURM_JOBID` 320GB of  node-local SSD storage

### Compute Nodes

 There are several ways to get access to compute nodes:

 - `getnodes <node-count>`: Blocks until the scheduler assigns nodes. Will output the hostnames of the acquired nodes -- participants can then SSH directly to those nodes.
 - `my_hadoop`: provisions an Hadoop cluster on the fly (more info to come soon)
 - `my_spark`: provisions a Spark cluster on the fly (more info to come soon)
 - `qsub`: Use the scheduler (slurm) to run a batch job (for users already familiar with batch job submission)

**Note:** Do not perform computation on login nodes (comet-ln)

### Environment

We currently have the BGPStream stack installed. More software will be added in the next days.

Installed tools/libraries:
 - `bgpreader` (https://bgpstream.caida.org/docs/tools/bgpreader)
 - `bgpcorsaro` (https://bgpstream.caida.org/docs/tools/bgpcorsaro)
 - PyBGPStream (http://bgpstream.caida.org/docs/api/pybgpstream)
 - `pip`: for installing Python packages (_do not use sudo_)