# Welcome to the Nanocloud Community wiki!

## What is «Nanocloud Community» ?

Nanocloud Community is a comprehensive platform to turn any application into a cloud solution.

## Introduction

[Nanocloud Software](https://www.nanocloud.com/) has developed an open source version of its product which allows any application to become available in a browser.  
Sources are freely available on [Github](https://github.com/Nanocloud) to build this version called [Nanocloud Community](https://github.com/Nanocloud/community).
However, we propose in this article to describe the fastest way to try Nanocloud Community with an automated installation.

Nanocloud Community architecture consists of 2 virtual machines. One is linux based; we call it the *API* VM. The latter is a Windows Server 2012R2 VM and is called the *Apps* VM.

The script used for this installation applies the following steps

-   check that the environment is compatible (Linux OS, RAM,
    virtualization capabilities)
-   download the *API* VM in charge of the web interface
-   launch the *API* VM
-   check that services are running

When the *API* VM is launched, a web interface is available. It is then possible, through this interface, to download the *Apps* VM (Windows Server 2012R2 in evaluation mode) and to boot it. This Windows VM is the host of all the applications you wish to make available in a browser.

In the following, the complete process, including checks and the first application deployment, is detailed.

### Prerequisites

To install **Nanocloud Community**, a Linux host is needed. Currently, it is recommended to use Debian 8 (Jessie) on this host.

Commands typed in the Linux host console must be launched as **root**.

Although Nanocloud Community may be installed in a virtual machine - nested mode is then mandatory, to launch the 2 VMs in a VM -, it is highly advised to prefer a bare-metal system to have a nice user experience. Indeed, using an application in a browser, with Nanocloud Community running in a VM, may lead to a slow response in a browser and does not show the true potential of the platform.

> If you really want to try Nanocloud Community in a VM, please note that it will not work in Virtualbox, since
> nested virtualization is not supported in this software. However, it should work in VMware (ESXi, Workstation) and
> in QEMU-KVM (Linux).

On the other hand, a good way to test Nanocloud Community is to use a bootable USB key with Linux installed on it (and enough space disk, as explained hereafter).

***Virtualization***

Nanocloud Community VMs are setup to run under [KVM](http://www.linux-kvm.org/) virtualization with [QEMU](http://wiki.qemu.org). Please note that the platform can be ran on other virtualization technologies and any public cloud provider. Contact [Nanocloud Software](https://www.nanocloud.com/) to have more details for other technologies.

Before installing it-self, Nanocloud Community will check that hardware acceleration for virtualization is present (Intel-VT or AMD-V). If not, installation will stop.

***RAM***

A minimum of **4GB** in RAM is needed to install the platform, but more is recommended. Please note that Nanocloud Community will stop its installation if there is less than 4GB in RAM.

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

    curl --progress-bar "http://community.nanocloud.com/nanocloud.sh" | sh

The following messages should then appear in your console:

```
######################################################################## 100.0%
2015/12/08 12:39:38 Activating *ip_forward*
2015/12/08 12:39:38 Downloading Nanocloud binaries
######################################################################## 100.0%
2015/12/08 12:39:42 Checking prerequisite…
2015/12/08 12:39:42   prerequisite OK
2015/12/08 12:39:42 Installation will proceed…
    To uninstall Nanocloud community, run the followind command:
    wget https://community.nanocloud.com/nanocloud_uninstall.sh -q -O - | sh
2015/12/08 12:39:42 Unpacking files…
2015/12/08 12:39:43   unpacking OK
2015/12/08 12:39:43 Starting API…
2015/12/08 12:39:43   NOTES: To automatically launch the API, run the following command as root:
2015/12/08 12:39:43   # update-rc.d "iaasAPI" defaults
2015/12/08 12:39:43   API OK
2015/12/08 12:39:43 Downloading Coreos…
##########                                                                14.0%
```

At the end of the download, the complete message looks like this:
```
######################################################################## 100.0%
2015/12/08 12:39:38 Activating *ip_forward*
2015/12/08 12:39:38 Downloading Nanocloud binaries
######################################################################## 100.0%
2015/12/08 12:39:42 Checking prerequisite…
2015/12/08 12:39:42   prerequisite OK
2015/12/08 12:39:42 Installation will proceed…
    To uninstall Nanocloud community, run the followind command:
    wget https://community.nanocloud.com/nanocloud_uninstall.sh -q -O - | sh
2015/12/08 12:39:42 Unpacking files…
2015/12/08 12:39:43   unpacking OK
2015/12/08 12:39:43 Starting API…
2015/12/08 12:39:43   NOTES: To automatically launch the API, run the following command as root:
2015/12/08 12:39:43   # update-rc.d "iaasAPI" defaults
2015/12/08 12:39:43   API OK
2015/12/08 12:39:43 Downloading Coreos…
######################################################################## 100.0%
2015/12/08 12:42:10 Coreos download finished
2015/12/08 12:42:10 Starting first VM…
2015/12/08 12:42:10 Testing connectivity…
nohup: redirecting stderr to stdout
2015/12/08 12:42:20 Setup complete
2015/12/08 12:42:20 You can now manage your platform on : https://localhost:8443
2015/12/08 12:42:20 Default admin credential:
2015/12/08 12:42:20 	Email: admin@nanocloud.com
2015/12/08 12:42:20 	Password: admin
2015/12/08 12:42:20 This URL will only be accessible from this host.

2015/12/08 12:42:20 Use the following commands as root to start, stop or get status information
2015/12/08 12:42:20     # /var/lib/nanocloud/scripts/start.sh
2015/12/08 12:42:20     # /var/lib/nanocloud/scripts/stop.sh
2015/12/08 12:42:20     # /var/lib/nanocloud/scripts/status.sh
```

At this step, Nanocloud Community is installed.

### Launch of the platform through its web interface
As described in the previous messages, Nanocloud Community is now available at [https://localhost:8443,](https://localhost:8443,/) with credendials *admin@nanocloud.com / admin*.

Please note that you will have to accept to navigate in *insecure* mode, since the used SSL certificates are self-signed and we use an IP and not a domain name (you can adapt this point for your needs).

You should then have a web interface that looks like the following screenshot:

![](wiki/img/ncommunity01.png)

and you can login with  **admin@nanocloud.com / admin** credentials:

![](wiki/img/ncommunity02.png)



After login, the following screen appears. It shows a service called *Haptic* which is available, i.e. already running.
![](wiki/img/ncommunity03a.png)

The other service is the windows VM that will host your applications. As proposed, you have to click on the Windows icon to download and install this VM.



![](wiki/img/ncommunity03b.png)

Since this VM is based on Windows Server 2012R2, from Microsoft, you are then invited to read and sign the Microsoft EULA. You are reminded that you are using an evaluation licence of a Microsoft operating system, for a limited period of time. Feel free to contact [Nanocloud Software](https://www.nanocloud.com/) if you need to use a commercial version of Microsoft Windows Server 2012R2.

![](wiki/img/ncommunity04.png)

The download starts after you have accepted the EULA.
Please note that the download of this VM may take time, depending on your Internet connection bandwidth.

![](wiki/img/ncommunity05.png)

When the VM is downloaded, it appears to be ready for its first boot:

![](wiki/img/ncommunity06.png)


By clicking on the windows icon, the Windows VM is automatically launched:
![](wiki/img/ncommunity07.png)

![](wiki/img/ncommunity08.png)


You are now ready to publish an application through the web interface.


### Publishing an application
#### Installation in the browser


The first step before publishing any application is to download the executable needed to install it. You can just drag&drop it in the "upload to VM" area.

![](wiki/img/ncommunity09.png)

As an example, we can choose the [Libre Office](https://www.libreoffice.org/download/libreoffice-fresh/?type=win-x86_64&version=5.0&lang=fr) installer for Windows 64bit. Once the file is locally downloaded on your host and dragged and dropped in the Nanocloud web interface, it is automatically uploaded to the Windows VM.

![](wiki/img/ncommunity10.png)

 Then, click on this installer and follow the steps to have Libre Office installed.

![](wiki/img/ncommunity11cor.png)

You can then follow the steps to install the software.

![](wiki/img/ncommunity12.png)

![](wiki/img/ncommunity13.png)

Libre Office is then installed, with a link on the desktop. This link will be used later to publish the application.
![](wiki/img/ncommunity14cor.png)

At this step, you can close the desktop tab to return in the Nanocloud Community admin portal.

Please note that the download phase may be long, depending on your bandwidth. Indeed, the Apps VM is about 4.5GB.

#### Publication through the browser
Back in the web portal, go in the Applications menu and click on "Publish".
![](wiki/img/ncommunity09cor.png)

A new tab opens in your browser to let you choose the application to publish. In the File Explorer, you can navigate in *Desktop* folder to choose the Libre Office executable.

![](wiki/img/publish01.png)

Once you've clicked on this icon, the publication starts automatically as displayed in the following screenshots.
![](wiki/img/publish02.png)

![](wiki/img/publish03.png)

Once you application has been published, the screen becomes black. You can then close the *hapticPowershell* tab in order to create users.

### User creation
In the Users tab, click on the blue icon to create a new user.

![](wiki/img/ncomm_user00a.png)

A new window popups in which you can enter *First Name*, *Last Name*, *Email* (which will be the login ID) and *Password" (twice).

![](wiki/img/ncomm_user00b.png)

![](wiki/img/ncomm_user00c.png)

The new user appears then in the list, just after the *admin*.

![](wiki/img/ncomm_user02.png)

Sign out to leave the admin portal. and login as the new created user.

### Using an application in the browser

The previously created user can use the URL [https://localhost:8443](https://localhost:8443) to login in order to launch a published application.

![](wiki/img/ncomm_user04.png)

This application will appear in the form of "*application name*_*user email*". Just click on it to launch the application.

![](wiki/img/ncomm_user05.png)

A login connection opens then in a new tab of your browser.
![](wiki/img/ncomm_user06.png)

and then your application in the browser
![](wiki/img/libreoffice01.png)

![](wiki/img/libreoffice02.png)

which can be displayed in full screen inside your browser.
![](wiki/img/libreoffice03.png)

You can then start to use your first application in your browser.
![](wiki/img/libreoffice04.png)

And that's it :)

## Compatibility

Nanocloud Community can be deployed on several platforms, such as

* Openstack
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
