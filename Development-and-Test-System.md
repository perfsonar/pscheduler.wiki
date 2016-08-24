**Note:** This material is adapted from the _pScheduler Developer's Guide_, which is contained in the pScheduler sources.  That document is the official version, but this should be enough to get started without having to read through the LaTeX source.

# Introduction

Development and test are supported on Red Hat Enterprise Linux and CentOS versions 6._x_ and 7._x_.  Note that for third-party tools maintained by Internet2, packages are not yet available for 7._x_.

**Note:**  This build should not be done on an existing perfSONAR system, as there are a few incompatibilities that have yet to be resolved.

# System Reqirements

* 32- or 64-bit Intel CPU.  (64-bit recommended)
* 2 GiB DRAM
* 10 GB disk
* Network connection which can reach the Internet, specifically GitHub, the PostgreSQL YUM repository at http://download.postgresql.org and a RHEL or CentOS mirror.

# Configuring a Development/Test System

## Install the Operating System

**NOTE:**  This assumes you will be using the graphical installer.

1. Boot the RHEL or CentOS install image.
1. Configure the language, keyboard, storage devices and hostname appropriately.
1. Configure the network interface(s) to connect automatically.
1. Configure the time, root password, and disk usage appropriately.
1. Select the `Minimal` software set for installation.  (Make sure to use `Minimal` and not `Minimal Desktop` or the default, which is described as being minimal.)
1. Finish the installation and reboot.
1. Log in as `root`.
1. On CentOS 6, `yum -y install openssh-clients`
1. `yum -y upgrade`
1. `poweroff`


If the system is a VirtualBox VM and you intend to use a shared folder for development, the VM must have the ability to create symbolic links on those filesystems.  This requires at least VirtualBox verion 5.0.5 and can be enabled by executing executing the following command on the host:

```
VBoxManage setextradata VM-NAME \
    VBoxInternal2/SharedFoldersEnableSymlinksCreate/SHARE-NAME 1
```
Where `VM-NAME` is the name of the VM and `SHARE-NAME` is the name of the share


## Get the pScheduler Sources and Prepare the System

1. Boot the system.
1. SSH into the machine as `root`.
1. `yum -y install git`
1. `git clone https://github.com/perfsonar/pscheduler.git`
1. `cp pscheduler/scripts/system-prep .`
1. If the system is a virtual machine hosted on VirtualBox on Linux or OS X and you wish to have your account and home directory available, configure the guest with a shared folder for your home directory and named to match your login (e.g., `/home/bob` as `bob`).  Then edit `system-prep`, uncomment and set the four environment variables at the top and attach the _VirtualBox Guest Additions_ CD image.
1. `./system-prep`

If the system is a virtual machine, this is a good point to create a snapshot or export it as an appliance.


## Build and Install pScheduler

pScheduler is divided into multiple packages, some of which have dependencies on others and each must be installed after being built.  You should, therefore, consider the build/development system expendable and not do development on a production system.

Other than the installation of finished packages, the build process does not produce by-products outside of the source directories.

Once you have a system configured as described above, build and install pScheduler by doing the following:

1. Log in as `root`
1. `cd ~/pscheduler`
1. `make`

Everything needed for pScheduler will be built and started on installation and subsequent system boots.

The effects of the installation or a failed build can be un-done with `make uninstall`.  That plus a clean build can be done with `make fresh`.

## Test the Installed System

A few brief tests can be run from the command line to make sure pScheduler is functioning properly:

```
# pscheduler task idle --duration PT5S
Task URL:
https://hostname/pscheduler/tasks/19b7b6e6-359e-4fde-9369-1f74aae4d503
Fetching first run...

Next run:
https://hostname/pscheduler/tasks/19b7b6e6-359e-4fde-9369-1f74aae4d503/runs/654f2910-c41a-4dd1-8f88-49e717ed4a75
Starts 2016-08-24T09:03:03-04:00 (~8 seconds)
Ends   2016-08-24T09:03:08-04:00 (~4 seconds)

Duration ... PT5S
```

```
# pscheduler task rtt --dest www.perfsonar.net
Task URL:
https://hostname/pscheduler/tasks/715e7b0e-2d4b-4fe8-a28b-7aba7d67680c
Fetching first run...

Next run:
https://hostname/pscheduler/tasks/715e7b0e-2d4b-4fe8-a28b-7aba7d67680c/runs/3dd4c392-ead2-405e-92a7-f56b26dcf769
Starts 2016-08-24T09:05:26-04:00 (~8 seconds)
Ends   2016-08-24T09:05:37-04:00 (~10 seconds)

1	internet2.edu. (207.75.164.248)  64 Bytes  TTL 63  RTT  32.5000 ms
2	internet2.edu. (207.75.164.248)  64 Bytes  TTL 63  RTT  33.0000 ms
3	internet2.edu. (207.75.164.248)  64 Bytes  TTL 63  RTT  31.8000 ms
4	internet2.edu. (207.75.164.248)  64 Bytes  TTL 63  RTT  32.6000 ms
5	internet2.edu. (207.75.164.248)  64 Bytes  TTL 63  RTT  33.9000 ms

0% Packet Loss  RTT Min/Mean/Max/StdDev = 31.862000/32.790000/33.969000/0.730000 ms
```

```
# pscheduler task trace --dest www.perfsonar.net
Task URL:
https://dev5/pscheduler/tasks/56597878-f6fa-4a5f-9744-db1ee3bb153c
Fetching first run...

Next run:
https://dev5/pscheduler/tasks/56597878-f6fa-4a5f-9744-db1ee3bb153c/runs/31b71315-bf74-42d9-a355-7127236cbb5c
Starts 2016-08-24T09:06:48-04:00 (~8 seconds)
Ends   2016-08-24T09:06:56-04:00 (~7 seconds)

1	10.0.2.2 0.2 ms
2	gateway.foo.org. (192.168.1.1) 2.3 ms
  ----8<---- TRIMMED FOR BREVITY ----8<----
15	mam-45.merit.edu. (192.122.200.45) AS237 40.5 ms
	  MERIT-AS-14 - Merit Network Inc., US
16	internet2.edu. (207.75.164.248) AS237 39.9 ms communication-administratively-prohibited
	  MERIT-AS-14 - Merit Network Inc., US
```
