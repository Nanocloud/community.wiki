# Welcome to the Nanocloud Community wiki!

## What is «Nanocloud Community» ?

Nanocloud Community is a comprehensive platform to turn any application into a cloud solution.

Current version: **0.2**

## Introduction

[Nanocloud Software](https://www.nanocloud.com/) has developed an open source version of its product which allows any application to become available in a browser.  
Sources are freely available on [Github](https://github.com/Nanocloud) to build this version called [Nanocloud Community](https://github.com/Nanocloud/community).
However, we propose in this article to describe the fastest way to try Nanocloud Community with an automated installation.

Nanocloud Community architecture consists of [Docker](https://www.docker.com) containers and one virtual machine. The latter is a Windows Server 2012R2 VM and is called the *Apps* VM.

The script used for this installation applies the following steps

-   check that the environment is compatible (Linux OS, RAM,
    virtualization capabilities)
-   download containers form Docker hub and launch them

When the *API* container is launched, a web interface is available. It is then possible, through this interface, to download the *Apps* VM (Windows Server 2012R2 in evaluation mode) and to boot it. This Windows VM is the host of all the applications you wish to make available in a browser.

In the following, the complete process, including checks and the first application deployment, is detailed.

### Prerequisites

To install **Nanocloud Community**, a Linux host is needed. Currently, it is recommended to use Debian 8 (Jessie) on this host. However, it should work on any recent Linux compatible with Docker.


Although Nanocloud Community may be installed in a virtual machine - nested mode is then mandatory, to launch the Apps VM in a VM -, it is highly advised to prefer a bare-metal system to have a nice user experience. Indeed, using an application in a browser, with Nanocloud Community running in a VM, may lead to a slow response in a browser and does not show the true potential of the platform.

> If you really want to try Nanocloud Community in a VM, please note that it will not work in Virtualbox, since
> nested virtualization is not supported in this software. However, it should work in VMware (ESXi, Workstation) and
> in QEMU-KVM (Linux).

On the other hand, a good way to test Nanocloud Community is to use a bootable USB key with Linux installed on it (and enough space disk, as explained hereafter).

***Virtualization***

Nanocloud Community VM is setup to run under [KVM](http://www.linux-kvm.org/) virtualization with [QEMU](http://wiki.qemu.org). Please note that the platform can be ran on other virtualization technologies and any public cloud provider. Contact [Nanocloud Software](https://www.nanocloud.com/) to have more details for other technologies.

Before installing it-self, Nanocloud Community will check that hardware acceleration for virtualization is present (Intel-VT or AMD-V). If not, installation will stop.

***RAM***

A minimum of **4GB** in RAM is needed to install the platform, but more is recommended. Please note that Nanocloud Community will stop its installation if there is less than 4GB in RAM.

***Disk space***

It is advised to have at least **8GB** of available disk space. Since the Apps virtual disk is sized to host up to 30GB of data, it is recommended to have 30GB and more.

***Packages***

The following software are mandatory to install Nanocloud Community :

    - docker
    - docker-compose
    - packer
    - curl or wget


When all of these requirements are satisfied, you can safely start the installation.



## Automated installation by script

As described in Nanocloud Software [Github repository](https://github.com/Nanocloud/community), a one line command is sufficient to proceed the complete installation.

Indeed, to deploy Nanocloud Community, just type the following (with root rights) in a terminal:
```c
    curl --progress-bar "http://community.nanocloud.com/nanocloud.sh" | sh
```

At this step, Nanocloud Community will be installed through containers which are downloaded from Docker Hub.

At the end of this installation, you can check which services are running with Docker:

```bash
$ docker ps
CONTAINER ID        IMAGE                                    COMMAND                  CREATED             STATUS              PORTS                                      NAMES
bc6914137a03        nanocloud/users-module:0.2               "./bin/users"            36 minutes ago      Up 36 minutes                                                  users-module
4d5382bf7ac7        nanocloud/history-module:0.2             "./bin/history"          36 minutes ago      Up 36 minutes                                                  history-module
b91457a58148        nginx:1.9                                "nginx -g 'daemon off"   36 minutes ago      Up 36 minutes       0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   proxy
6991e952394f        nanocloud/guacamole-client:0.2           "catalina.sh run"        36 minutes ago      Up 36 minutes       8080/tcp                                   guacamole-client
790df133b2ef        nanocloud/apiiaas-module:0.2             "./iaasAPI"              37 minutes ago      Up 37 minutes       8082/tcp                                   apiiaas-module
cb9fe844bef6        rabbitmq:3.5                             "/docker-entrypoint.s"   37 minutes ago      Up 37 minutes       4369/tcp, 5671-5672/tcp, 25672/tcp         rabbitmq
bfc0418ec3b2        nanocloud/nanocloud-backend:0.2          "./nanocloud"            38 minutes ago      Up 37 minutes       8080/tcp                                   nanocloud-api
8755f86d2b2c        glyptodon/guacd:0.9.8                    "/usr/local/sbin/guac"   38 minutes ago      Up 38 minutes       4822/tcp                                   guacamole-server
3c4557a2de6e        nanocloud/ldap-module:0.2                "./bin/ldap"             39 minutes ago      Up 24 minutes                                                  ldap-module
ebee30416651        postgres:9.4                             "/docker-entrypoint.s"   39 minutes ago      Up 39 minutes       5432/tcp                                   postgres
6c55f76aa9a5        nanocloud/iaas-module:0.2                "./bin/iaas"             40 minutes ago      Up 37 minutes                                                  iaas-module
10ebed87ffb9        nanocloud/apps-module:0.2                "./bin/apps"             40 minutes ago      Up 36 minutes                                                  apps-module
dbfbf036e7b7        cpuguy83/docker-grand-ambassador:0.9.1   "/usr/bin/grand-ambas"   40 minutes ago      Up 40 minutes                                                  ambassador
```

### Launch of the platform through its web interface
Nanocloud Community is now available at [https://localhost:443,](https://localhost:443,/) with credendials *admin@nanocloud.com / admin*.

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

A new window popups in which you can enter *First Name*, *Last Name*, *Email* (which will be the login ID) and *Password* (twice).

![](wiki/img/ncomm_user00b.png)

![](wiki/img/ncomm_user00c.png)

The new user appears then in the list, just after the *admin*.

![](wiki/img/ncomm_user02.png)

Sign out to leave the admin portal. and login as the new created user.

### Using an application in the browser

The previously created user can use the URL [https://localhost:443](https://localhost:443) to login in order to launch a published application.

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
