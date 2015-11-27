# Welcome to the Nanocloud Community wiki!

## What is «Nanocloud Community» ?

Nanocloud Community is a comprehensive platform to turn any application into a cloud solution.

## Introduction

[Nanocloud Software](https://www.nanocloud.com/) has developed an open source version of its product which allows any application to become available in a browser.  
Sources are freely available on [Github](https://github.com/Nanocloud) to build this version called [Nanocloud Community](https://github.com/Nanocloud/community).
However, we propose in this article to describe the fastest way to try Nanocloud Community with an automated installation.

Nanocloud Community architecture consists of 2 virtual machines. One is linux based; we call it the *Haptic* VM. The latter is a Windows Server 2012R2 VM and is called the *Apps* VM.

The script used for this installation applies the following steps

-   check that the environment is compatible (Linux OS, RAM,
    virtualization capabilities)
-   download the *Haptic* VM in charge of the web interface
-   launch the *Haptic* VM
-   check that services are running

When the *Haptic* VM is launched, a web interface is available. It is then possible, through this interface, to download the *Apps* VM (Windows Server 2012R2 in evaluation mode) and to boot it. This Windows VM is the host of all the applications you wish to make available in a browser.

In the following, the complete process, including checks and the first application deployment, is detailed.

### Prerequisites

To install Nanocloud Community, a Linux host is needed. Currently, it is recommended to use Debian 8 (Jessie) on this host.

Commands typed in the Linux host console must be launched as **root**.

Although Nanocloud Community may be installed in a virtual machine - nested mode is then mandatory, to launch the 2 VMs in a VM -, it is highly advised to prefer a bare-metal system to have a nice user experience. Indeed, using an application in a browser, with Nanocloud Community running in a VM, may lead to a slow response in a browser and does not show the true potential of the platform.

*If you really want to try Nanocloud Community in a VM, please note that it will not work in Virtualbox, since nested virtualization is not supported in this software. However, it should work in Parallels (Mac), in VMware (ESXi, Workstation) and in QEMU-KVM (Linux).*

On the other hand, a good way to test Nanocloud Community is to use a bootable USB key with Linux installed on it (and enough space disk, as explained hereafter).

***Virtualization***

Nanocloud Community VMs are setup to run under [KVM](http://www.linux-kvm.org/) virtualization with [QEMU](http://wiki.qemu.org). Please note that the platform can be ran on other virtualization technologies and any public cloud provider. Contact [Nanocloud Software](https://www.nanocloud.com/) to have more details for other technologies.

Before installing it-self, Nanocloud Community will check that hardware acceleration for virtualization is present (Intel-VT or AMD-V). If not, installation will stop.

***RAM***

A minimum of **2GB** in RAM is needed to install the platform, but 4GB and more is recommended. Please note that Nanocloud Community will stop its installation if there is less than 2GB in RAM.

***Disk space***

It is advised to have at least **8GB** of available disk space. Since the Apps virtual disk is sized to host up to 30GB of data, it is recommended to have 30GB and more.

***Network***

To join the VMs with various protocols (http/https, rdp, ssh), IP forwarding must be activated. The latter is achieved with the following command:

    sysctl -w net.ipv4.ip_forward=1

***Administration rights***

Installation requires to have the highest administration rights (*root* or a user with *sudo* rights), in particular for the network automated setup.


When all of these requirements are satisfied, you can safely start the installation.



## Automated installation by script

As described in Nanocloud Software [Github repository](https://github.com/Nanocloud/community), a one line command is sufficient to proceed the complete installation.

Indeed, to deploy Nanocloud Community, juste type the following (with root rights) in a terminal:

    wget "http://community.nanocloud.com/nanocloud.sh" -O - | sh

The following messages should then appear in your console:

```
    # wget "http://community.nanocloud.com/nanocloud.sh" -O - | sh
    --2015-10-20 19:31:05--  http://community.nanocloud.com/nanocloud.sh
    Resolving community.nanocloud.com (community.nanocloud.com)... 178.33.226.140
    Connecting to community.nanocloud.com (community.nanocloud.com)|178.33.226.140|:80... connected.
    HTTP request sent, awaiting response... 301 Moved Permanently
    Location: https://community.nanocloud.com/nanocloud.sh [following]
    --2015-10-20 19:31:10--  https://community.nanocloud.com/nanocloud.sh
    Connecting to community.nanocloud.com (community.nanocloud.com)|178.33.226.140|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 450 [application/octet-stream]
    Saving to: ‘STDOUT’
    -                                 100%[============================================================>]     450  --.-KB/s   in 0s
    2015-10-20 19:31:10 (5.50 MB/s) - written to stdout [450/450]
    --2015-10-20 19:31:10--  https://community.nanocloud.com/nanocloud
    Resolving community.nanocloud.com (community.nanocloud.com)... 178.33.226.140
    Connecting to community.nanocloud.com (community.nanocloud.com)|178.33.226.140|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 306568952 (292M) [application/octet-stream]
    Saving to: ‘STDOUT’
    -                                 100%[============================================================>] 292.37M  30.0MB/s   in 11s
    2015-10-20 19:31:22 (26.1 MB/s) - written to stdout [306568952/306568952]
    2015/10/20 19:31:22 Checking prerequisite…
    2015/10/20 19:31:22   prerequisite OK
    2015/10/20 19:31:22 Installation will proceed…
    2015/10/20 19:31:22     To uninstall Nanocloud community, run the followind command:
    2015/10/20 19:31:22     curl https://community.nanocloud.com/nanocloud_uninstall.sh | sh
    2015/10/20 19:31:22 Unpacking files…
    2015/10/20 19:31:29   unpacking OK
    2015/10/20 19:31:29 Starting API…
    2015/10/20 19:31:30   NOTES: To automatically launch the API, run the following command as root:
    2015/10/20 19:31:30   # update-rc.d "iaasAPI" defaults
    2015/10/20 19:31:30   API OK
    2015/10/20 19:31:30 Booting first VM…
    2015/10/20 19:31:30   boot first VM OK
    2015/10/20 19:31:48 Setup complete
    2015/10/20 19:31:48 You can now manage your platform at this URL : https://10.211.207.90:8490
    2015/10/20 19:31:48 Default admin credential:
    2015/10/20 19:31:48     Email: admin@nanocloud.com
    2015/10/20 19:31:48     Password: admin
```

In our case, we have used a system with an IP equal to 10.211.207.90.

As described in the previous messages, Nanocloud Community is now available at [https://10.211.207.90:8490,](https://10.211.207.90:8490,/) with credendials *admin@nanocloud.com / admin*. Please note that you will have to accept to navigate in *insecure* mode, since the used SSL certificates are self-signed and we use an IP and not a domain name (you can adapt this point for your needs).

You should then have a web interface that looks like the following screenshot (with your IP):

![](wiki/img/ncomm1.png)


After login with *admin@nanocloud.com / admin* credentials, the following screen appears:

![](wiki/img/ncomm2_nostats.png)

You are now ready for the next steps through the web interface.


### Launch of the platform through its web interface

You are now able to download the Apps VM, by clicking on the Windows icon as proposed in the web interface:

![](wiki/img/ncomm2_nostats_click.png)

 

You are then invited to read and sign the Microsoft EULA. You are reminded that you are using an evaluation licence of a Microsoft operating system, for a limited period of time. Once again, feel free to contact [Nanocloud Software](https://www.nanocloud.com/) if you need to use a commercial version of Microsoft Windows Server 2012R2.

![](wiki/img/ncomm3_eula_nostats.png)

 

Once you have signed the EULA, your download starts.

![](wiki/img/ncomm4_dl_nostats.png)

Please note that the download phase may be long, depending on your bandwidth. Indeed, the Apps VM is about 4.5GB.


## Compatibility

Nanocloud Community can be deployed on several platforms, such as

* Openstack
* Azure
* AWS
* Baremetal
* Development platforms

## License

Nanocloud community is free software; you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

Nanocloud community is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
