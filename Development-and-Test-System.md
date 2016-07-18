**Note:** This material is adapted from the _pScheduler Developer's Guide_, which is contained in the pScheduler sources.  That document is the official version, but this should be enough to get started without having to read through the LaTeX source.

# Introduction

Development and test are supported on Red Hat Enterprise Linux and CentOS versions 6._x_ and 7._x_.  Note that for third-party tools maintained by Internet2, packages are not yet available for 7._x_.

**Note:**  This build should not be done on an existing perfSONAR system, as there are a few incompatibilities that have yet to be resolved.

# System Reqirements

* 32- or 64-bit Intel CPU.  (64-bit recommended)
* 2 GiB DRAM
* 10 GB disk
* Network connection which can reach the Internet, specifically the PostgreSQL YUM repository at http://download.postgresql.org and a RHEL or CentOS mirror.

# Configuring a Development/Test System

1. Boot the RHEL or CentOS install image.
1. Configure the language, keyboard and storage devices appropriately.
1. Configure the network interface(s) to connect automatically.
1. Configure the time, root password, and disk usage appropriately.
1. Use the _Minimal_ configuration for installation.
1. Finish the installation and reboot.
1. Log in as `root`.
1. On CentOS 6, `yum -y install openssh-clients`
1. `yum -y upgrade`
1. Reboot
1. Copy the file `scripts/system-prep` from the pScheduler source distribution onto the new machine and place it on the new system in `/tmp`.
1. If the system is a virtual machine hosted on VirtualBox on Linux or OS X and you wish to have your account and home directory available, configure the guest with a shared folder for your home directory and named to match your login (e.g., `/home/bob` as `bob`).  Then edit `system-prep`, uncomment and set the four environment variables at the top and attach the _VirtualBox Guest Additions_ CD image.
1. `/tmp/system-prep`

If the system is a VirtualBox VM and you intend to use a shared folder for development, the VM must have the ability to create symbolic links on those filesystems.  This requires at least VirtualBox verion 5.0.5 and can be enabled by shutting down the guest and executing executing the following command on the host:

```
VBoxManage setextradata VM-NAME \
    VBoxInternal2/SharedFoldersEnableSymlinksCreate/SHARE-NAME 1
```

If the system is a virtual machine, this is a good point to create a snapshot or export it as an appliance.


# Building and Installing pScheduler

pScheduler is divided into multiple packages, some of which have dependencies on others and each must be installed after being built.  You should, therefore, consider the build/development system expendable and not do development on a production system.

Other than the installation of finished packages, the build process does not produce by-products outside of the source directories.

Once you have a system configured as described above, build and install pScheduler by doing the following:

1. Copy the pScheduler source distribution (https://github.com/perfsonar/pscheduler/tarball/master) onto the system.
1. Become `root`.
1. Unpack the source distribution.
1. `cd /path/to/pScheduler/sources`
1. `make`

Everything needed for pScheduler will be built and started on installation and subsequent system boots.

The effects of the installation can be un-done with `make uninstall`, and that plus a build can be done with `make fresh`.

