
# High Performance Computing Cluster Documentation at The Wistar Institute

Welcome to the wiki for The Wistar Institute's HPC Cluster (wi-hpc). This wiki is designed to to provide guidance and insight needed to navigate and leverage the capabilities of wi-hpc.

Please see [News](/News.md) for the most up to date annoucments regarding wi-hpc.

## About the HPC Cluster

A high performance computing (HPC) cluster is a collection of networked computers and data storage. Individual servers in this cluster are called nodes. Our cluster are only accessible to researchers remotely; your gateways to the cluster are the **login nodes**. From these nodes, you view files and dispatch jobs to other nodes across the cluster configured for computation, called  **compute nodes**. The tool we use to manage these jobs is called a **job scheduler**. All compute nodes on a cluster mount a **shared filesystem**; a file server or set of servers store files on a large array of disks. This allows your jobs to access and edit your data from any compute node. See our summary of the [hardware and resources](hardware.md) we maintain, to understand the details of each component at Wistar.

![HPC Architecture](assets/img/hpc-arch.png)

## What's New

The WI-HPC Cluster is a rebuild of the previous cluster with a new version of cluster manager software (Bright 9.2), scheduler/workflow manager (SLURM 22.05), core operating system (Rocky Linux 8), and module based software installations (Lua).

## Key Changes

### Scheduling Prioritization Changes

The new cluster will leverage [Slurm's FairShare](https://slurm.schedmd.com/fair_tree.html) algorithm to determine the priority of jobs in the queue.  THe old system utilized a First In First Out (FIFO) policy, with the option to backfill for small jobs.   The new priory system will decrease the priority of users who have consumed lots of resources to ensure that all users get their "fair share" of resources.  

### Resource Allocations

The new cluster will now restrict users workloads by CPU and Memory using Linux CGroups to ensure that users jobs will not expand beyond requested/allocated resources.   Jobs that exceed memory requirements will now receive an Out Of Memory (OOM) error and be automatically killed.  These constraints will ensure that one users job on a node do not interfere with another users jobs.  

## Getting Help

To best serve the research community, we provide support through the Wistar IT Helpdesk System.  All requests for support should have a ticket created in order for Wistar IT to appropriately track, respond, and report on issues.

To submit requests, issues, or questions please send an email to the IT Helpdesk at [helpdesk@wistar.org](mailto:helpdesk@wistar.org). Where applicable, please include the following information:

* Your netid
* Cluster
* Partition name
* Job ID(s)
* Error messages
* Command used to submit the job(s)
* Path(s) to scripts called by the submission command
* Path(s) to output files from your jobs
