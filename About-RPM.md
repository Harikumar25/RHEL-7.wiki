```
To install a package

# rpm -i package.rpm
# rpm -ivh package.rpm

Upgrading to a New package 
# rpm -Uvh new-package.rpm

Now imagine the situation where the new version of Samba you've just installed is not compatible with your applications, what to do? Answer: Upgrade to the old version. You can call this a "Downgrade" if you want. The command for install the Old package will be:

# rpm -Uvh --oldpackage Samba-old-version.rpm

Where "--oldpackage" option says that Samba package version is older than the one installed. The command will remove the installed version and then install the Samba-old-ver.rpm

To remove a package 

# rpm -e package
# rpm -e --test package
# rpm -e --repackage package

If another package(s) depends on it, RPM will not permit the erase. You can see a list of packages that requires the RPM package you're trying to erase by executing:

# rpm -q --whatrequires kernel
In this case it will print the packages that depends on Kernel,


If you want to know all installed packages on your system

# rpm -qa
# rpm -qa | grep -i python

Imagine that we'd like to query a package that are not installed.
# rpm -qpi vnc-server-4.0-0.beta4.3.2.i386.rpm


To list content on the rpm file

# rpm -qpl  file.rpm

List the package specific scriptlet(s) that are used as part of the installation and uninstallation processes

# rpm -qp --scripts file.rpm

Extract cpio archive from RPM Package Manager (RPM) package

# rpm2cpio file.rpm | cpio -idmv

-i = extract
-d = make directories
-m = preserve modification time
-v = verbose

```