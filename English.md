## What is Drubuntu<a name="what-is-drubuntu"></a>

Drubuntu is a development platform fpr Druüal 7 and drupal 8 based on Ubuntu. It brings a stabel and easy to use development server in addition to features like memcahce apc varnish uuploadprogress, etc. You are also able to install the desktop environment of Your choice. As development IDE you can either use Aptana Studio 3 or GitHubs brand new Atom Text editor. 

## Installation<a name="installation"></a>

There are two different Ways to install Drubuntu

### in an existing system
[click here](https://github.com/drubuntu/installation/blob/master/README.md/#installation)
###From a downloadable ISO
[click here](https://github.com/drubuntu/installation/blob/master/README.md/#iso)

## Passwords<a name="passwords"></a>

### Drupal 7 and Drupal 8

username: admin

password: 123456

### MySql

user:     root

password: MyRoot

### User credentials

User:     drupal 

password: drupal

### Mysql databases Drupal 7 Drupal 8

User:     drupal 

password: drupal


## Change passwords<a name="chage-passwords"></a>

## How to set up an host only adapter to comunicate with the vms host<a name="host-only-adapter"></a>

##Virtual Box

1. Add an host Only adapter for Virtual Box by pressing CTRL+G and opening the network dialogue
2. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" />  Click on host nly Adapters and then the add button on the right
![Choosing Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-host-only-adapter-dialouge.png)

![Host Only Adapter Added](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-host-only-adapter-added.png)

3. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" />  Add the host only adapter to Windows.
![Adding Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-network-adding-host-only-adapter.png)

4. <img src="http://drubuntu.github.io/drubuntu/images/wiki/select.png" height="128px" widthh="128px" style="float:left;" /> choose virtual host only adapter
![Choosing Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/vmware-network-adapter-settings.png)
5. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click finish
6. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-sharing-center.png" height="128px" widthh="128px" style="float:left;" /> Go to Network and sharing center in your windows control panel 
7. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click "Change adapter Settings" on the left side of the window.
8. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-adapter.png" height="128px" widthh="128px" style="float:left;" />right click  VMware Network Adapter VMnet1 and select status.
9. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> Click the details button
10. <img src="http://drubuntu.github.io/drubuntu/images/wiki/note.png" height="128px" widthh="128px" style="float:left;" />  Note the ipv4 address and the ipv4 netmask somewhere.
11. <img src="http://drubuntu.github.io/drubuntu/images/wiki/power.png" height="128px" width="128px" style="float:left;"  /> Power on your virtual Machine with Drubuntu
12. <img src="http://drubuntu.github.io/drubuntu/images/wiki/terminal.png" height="128px" widthh="128px" style="float:left;" />  Enter sudo dru-setip
13. You'll see the following assistant:
14. After the reboot you can edit your Windows host file and access your sites on windows

## VMware

1. Go to Virtual Machines settings Page
![Recommended Settings For Installation](https://drubuntu.github.io/drubuntu/images/wiki/vmware-requirememts-installation.png)
2. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" />  Click the Add button
3. <img src="http://drubuntu.github.io/drubuntu/images/wiki/select.png" height="128px" widthh="128px" style="float:left;" /> choose virtual host only adapter
![Choosing Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/vmware-network-adapter-settings.png)
4. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click finish
5. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-sharing-center.png" height="128px" widthh="128px" style="float:left;" /> Go to Network and sharing center in your windows control panel 
6. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click "Change adapter Settings" on the left side of the window.
7. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-adapter.png" height="128px" widthh="128px" style="float:left;" />right click  VMware Network Adapter VMnet1 and select status.
8. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> Click the details button
9. <img src="http://drubuntu.github.io/drubuntu/images/wiki/note.png" height="128px" widthh="128px" style="float:left;" />  Note the ipv4 address and the ipv4 netmask somewhere.
10. <img src="http://drubuntu.github.io/drubuntu/images/wiki/power.png" height="128px" width="128px" style="float:left;"  /> Power on your virtual Machine with Drubuntu
11. <img src="http://drubuntu.github.io/drubuntu/images/wiki/terminal.png" height="128px" widthh="128px" style="float:left;" />  Enter sudo dru-setip
12. You'll see the following assistant:
13. After the reboot you can edit your Windows host file and access your sites on windows


## How to access Drupal<a name="access-drupal-project-websites"></a>
You can access drupal in serveral differen way:

Drupal 7 is reachable at http://drupal.dev  and www.drupal.dev
Drupal8  is reachable at http://drupal8.dev and www.drupal8,dev

If you like to use Windows to edit your site you can follow the guide above and add these domains to your hosts config file
## How to set up a second site<a name="multisite-setup"></a>

## How to set up a sub domain<a name="subdomain-setup"></a>

## Features<a name="features"></a>

##Installation of features and desktop environments <a name="install-features"></a>