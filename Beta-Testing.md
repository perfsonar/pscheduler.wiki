Thanks for your interest in beta testing pScheduler.

# Installing a System

To begin, you'll need a system with pScheduler installed.  There are several ways to make this happen:

* **[[Docker Multi-Container|Docker-Local-Demo]]** - A completely self-contained demonstration that can be run on any system that supports Docker.  This is the easiest way to try all of pScheduler's features without having to set up multiple machines.  It has three systems on a private network that can reach each other for running all tests in primary and third-party modes.

* **[[RHEL/CentOS System from RPMs|Installing-from-RPMs]]** - This is suitable for use on a real system or a virtual machine running Red Hat Enterprise Linux or CentOS version 6._x_ or 7._x_.  (Debian is still being packaged.)

* **[[Build from Source|Development-and-Test-System]]** - For hearty souls who want to do it from scratch, this takes you through configuring a development and test system, getting and building the sources on a real or virtual machine running Red Hat Enterprise Linux or CentOS version 6._x_ or 7._x_.

* **Virtual Machine Appliance** - Coming soon if there's demand for it.


# Learning About pScheduler

* **[[Nomenclature]]** - What pScheduler calls things and how things flow through the system
* **[[Data Types|Data-Types]]** - Definitions of some of the data types used by pScheduler
* **[[Command-Line Interface User's Guide|CLI-User's-Guide]]** - Descriptions of how to use pScheduler's command-line interface.

# Beta Hosts

These systems are involved in the pScheduler beta test.  Note that these systems are standalone systems running pScheduler, not full perfSONAR nodes.

* `perfsonardev2.internet2.edu` - _Coming Soon_ - This runs the daily build and will be treated as semi-production.
* `perfsonardev1.internet2.edu` - This is a development system, but it should be available most of the time.  If you experience anything flaky, there's probably development going on.  Use `perfsonardev2.internet2.edu` instead.
* `pschedulerhawaii.ps.uhnet.net`
* `pscheduler-dev.grnoc.iu.edu`
* `???.pacwave.net` - _Coming Soon_




