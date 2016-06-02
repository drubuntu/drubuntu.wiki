This is currently **deprecated** because Drubuntu is no longer aviable for 14.04 we are on 16.04 now

## What is Drubuntu <a name="what-is-drubuntu"></a>

Drubuntu is a development platform for Druüal 7 and Drupal 8 based on Ubuntu. It brings a stable and easy to use development server in addition to features like Memcahced, APC, Varnish, Uploadprogress, etc. You are also able to install the desktop environment of Your choice. 

As development IDE you can either use Aptana Studio 3 or GitHubs brand new Atom Text editor. The Idea behind Drubuntu is to make the set up of a development environment as easy as possible. just put the ISO into a virtual machine software and there you go. everything is fully automated so that you don't have to configure anything if you don't like to.

## What you got!<a name="what-you-got"></a>

- Apache MySql Lamp Server preconfigured
- [Nodejs](http://nodejs.org/)
- [Ruby](https://www.ruby-lang.org)
- [Sass](http://sass-lang.com/)
- [Compass](http://compass-style.org/)
- [Grunt](http://gruntjs.com/)
- [Git](http://git-scm.com/)
- [Drush 7.x](http://github.com/drush-ops/drush)
- [Drupal 7.x](https://www.drubpal.org)
- [Drupal 8.x](https://www.drupal.org/drupal-8.0)
- + [Features](#features)
- + [Desktops](#desktops)
- + some script-fu to  handele multi-sites and subdomains as well as ip configuration.

## Installation<a name="installation"></a>

There are two different ways to install Drubuntu:

### in an existing system
[click here](https://github.com/drubuntu/installation/blob/master/README.md/#installation)
###From a downloadable ISO:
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


## Change passwords <a name="chage-passwords"></a>

###Change user password if you installed Drubuntu trough the ISO Image

if you are logged in as drupal and want to change your password type

```Shell
sudo passwd drupal
```

### Change password for the MySQL Root user

If you have installed Drubuntu either trough the ISO or just with the script your MySQL password will be changed to MyRoot to be able to create databases while the initial setup runs. To change this enter:

```Shell
mysql_secure_installation
```

To change either Drupal 7 or Drupal 8 admin password enter:  

```Shell
either
cd /public_html/d7
drush upwd admin --password="SOMEPASSWORD"
or
cd /public_html/d8
drush upwd admin --password="SOMEPASSWORD"
```
## List of commands <a name="commands"></a>

Drububtu offers a few commands to interact quickly with your system, even when you are on an ssh-console or your teminal
```Shell
dru-setip 
```
Setting up a second host only adapter to communicate with your windows host. [See also ](#host-only-adapter)
```Shell
dru-newsite 
```
Adds a new multisitee for Drupal 7 or Drupal 8
```Shell
dru-newsubdomain 
```
Adds a subdomain for either Drupal 7 or Drupal 8
```Shell
dru-setwallpaper 
```
Changes the Wallpaer if you have a Desktop installed (currently not working)
```Shell
dru-quickhelp 
```
Gives some quick hints about Drubuntu but nothing else than this wiki.

**Hint**: Most of them requires `sudo` in front.

## Features<a name="features"></a>

Currently Drubuntu provides the following features:

- APC for PHP
- xDebug for PHP
- [Memcahced](http://memcached.org/) for Drupal 7
- [Varnish](https://www.varnish-cache.org/) for Drupal 7
- GitHub's [Atom Text Editor](https://atom.github.io/atom)
- [Aptana Studio 3](http://aptana.com)
- Advanced git support for Aptana Studio 3
- Xdebug Support for Aptana Studio 3
- ProFTPd to exchange files with windows easily and support Drupal's installation features.
- A collection of the most popular browsers to test your Drupal projects
- [Bootstrap 3](http://getbootstrap.com) with sass for Drupal 7 (Grunt Sass and Bootstrap are delivered)

##Installation of features and desktop environments <a name="install-features"></a>

For features: Enter `sudo dru-features` and choose a feature you like-
For Desktops: Enter `dru-desktopchooser` and choose the Desktop you like.

To see a selection of installable desktops your can visit our [Website](drubuntu.github.io/drubuntu)

 <a name="desktops"></a>

- Cinnamon
- Enlightenment
- Gonme 3
- KDE
- LXDE
- MATE
- Pantheon
- Unity
- Xfce

With the exception of Unity all desktops are installed with less tools as possible to give your the most available freedom with the software we are choosing. 

## How to access Drupal <a name="access-drupal-project-websites"></a>
You can access drupal in serveral differen way:

Drupal 7 is reachable at http://drupal.dev  and www.drupal.dev

Drupal8  is reachable at http://drupal8.dev and www.drupal8,dev

If you like to use Windows to edit your site you can follow the guide above and add these domains to your hosts config file
## How to set up a second site <a name="multi-site-setup"></a>

Enter `sudo dru-newite` and follow the advice.

## How to set up a sub domain <a name="subdomain-setup"></a>

Enter `sudo dru-newsubdomain` and follow the advice.

### How to update Drubuntu? <a name="update"></a>

We now have an easy way to update Drubuntu if you have installed a beta copy, already

```Shell
wget drubuntu.github.io/drubuntu/update.sh && chmod +x update.sh && sudo ./update.sh
```












---
---

## How to set up an host only adapter to communicate with the vm's host<a name="host-only-adapter"></a>

##Virtual Box <a name="host-only-adapter"></a>

1. Add an host Only adapter for Virtual Box by pressing CTRL+G and opening the network dialogue

2. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" />  Click on host nly Adapters and then the add button on the right
![Choosing Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-network-host-only-adapter-dialog.png)

3. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" />  Add the host only adapter to Windows.
![Adding Host Only Adapter](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-network-adding-host-only-adapter.png)

4. Go to you machines settings page and select the network section. From the tabs in the right of the windows choose "Adapter 2". 

Adjust the settings according to the iage brlow:

![Second Network Adapter Settings](https://drubuntu.github.io//drubuntu/images/wiki/virtualbox-host-only-adapter-settings.png)

5. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click finish
6. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-sharing-center.png" height="128px" widthh="128px" style="float:left;" /> Go to Network and sharing center in your windows control panel 
7. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> click "Change adapter Settings" on the left side of the window.
8. <img src="http://drubuntu.github.io/drubuntu/images/wiki/network-adapter.png" height="128px" widthh="128px" style="float:left;" />right click  VMware Network Adapter VMnet1 and select status.
9. <img src="http://drubuntu.github.io/drubuntu/images/wiki/click.png" height="128px" widthh="128px" style="float:left;" /> Click the details button
10. <img src="http://drubuntu.github.io/drubuntu/images/wiki/note.png" height="128px" widthh="128px" style="float:left;" />  Note the ipv4 address and the ipv4 netmask somewhere.
11. <img src="http://drubuntu.github.io/drubuntu/images/wiki/power.png" height="128px" width="128px" style="float:left;"  /> Power on your virtual Machine with Drubuntu
12. <img src="http://drubuntu.github.io/drubuntu/images/wiki/terminal.png" height="128px" widthh="128px" style="float:left;" />  Enter sudo dru-setip
13. You'll see the following assistant:
<img src="http://drubuntu.github.io/drubuntu/images/wiki/virtualbox-setip.png"  style="float:left;" />
14. After the reboot you can edit your Windows host file and access your sites on windows
<img src="http://drubuntu.github.io/drubuntu/images/wiki/virtualbox-hosts.png" style="float:left;" />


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
<img src="http://drubuntu.github.io/drubuntu/images/wiki/setip.png"  style="float:left;" /> 
13. After the reboot you can edit your Windows host file and access your sites on windows