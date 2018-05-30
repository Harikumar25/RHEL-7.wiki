```

What is a sosreport ?

The sosreport command is a tool that collects configuration details, system information and diagnostic information from a Red Hat Enterprise Linux system. For instance: the running kernel version, loaded modules, and system and service configuration files. 

The output of sosreport is the common starting point for Red Hat support engineers when performing an initial analysis of a service request for a Red Hat Enterprise Linux system

How to run sosreport:

Once the sos package has been installed, issue the following command to run sosreport:
Note: sosreport requires root permissions to run.

# sosreport

The command will normally complete within a few minutes on Red Hat Enterprise Linux 6.Once completed, sosreport will generate a compressed a file under /tmp (for RHEL6 and earlier) or under /var/tmp (for RHEL7 and later). 

To avoid the need to enter user and account information interactively the command may be run in batch mode by use of the --batch option. In this case user information is obtained from the system RHN configuration files:

# sosreport --batch

To list available modules (plug-ins) use the following command:

# sosreport -l

To temporarily turn off a module:

Include it in a comma-separated list of modules passed to the -n/--skip-plugins option.
For instance, to temporarily disable both the kvm and amd modules (if broken):

# sosreport -n kvm,amd

Running sosreport on RHN Proxy Server :
To capture more detailed information on RHN Proxy Server, run the following command:
# sosreport -o rhn

Installing sosreport:

# yum install sos
or
# rpm -ivh sos-<version>.noarch.rpm

How to generate sosreport from the rescue environment

# chroot /mnt/sysimage
# sosreport 

Once sosreport generation completes, it will provide the output in the /tmp directory while the user is in the chroot environment. Exit the chroot environment and locate the sosreport generated in the /mnt/sysimage/tmp directory.
Note: While rescue mode will attempt to bind the mount points to /mnt/sysimage sometimes this fails and the following error is seen when attempting to run the sosreport:

error on sosreport: no such file or directory /dev/urandom

If this error is seen type the following commands to first exit the chroot'ed environment and mount the necessary data:

# exit <-- this will exit the chroot'ed environment
# mount -o bind /dev /mnt/sysimage/dev
# mount -o bind /sys /mnt/sysimage/sys
# mount -o bind /proc /mnt/sysimage/proc
# chroot /mnt/sysimage

and then run the sosreport as stated above.
```