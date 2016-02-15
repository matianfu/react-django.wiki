We need a Ubuntu 14.04 virtual machine, with chromium browser, sublime 3 text editor, and a few other tools installed.

# Installing VM

select `ubuntu-14.04.3-desktop-amd64.iso` from aliyun mirror.

http://mirrors.aliyun.com/ubuntu-releases/14.04.3/

# Update

choose `mirrors.aliyun.com` in system settings as apt source server.

```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
```

# Install Tools

```
sudo apt-get install vim git tree curl chromium-browser
```

# Install Sublime 3

Sublime 3 is a proprietary software. It has excellent support from many programming languages.

https://www.sublimetext.com/3

Choose `Ubuntu 64 bit` version on the page.

```
$ wget https://download.sublimetext.com/sublime-text_build-3103_amd64.deb
$ sudo dpkg -i sublime-text_build-3103_amd64.deb
```

This will install Sublime 3 on your Ubuntu. If you encountered some error message saying that some dependencies unmet, you can use `apt-get` to fix it.

```
$ sudo apt-get -f install
```

This will install all dependencies as well as Sublime 3.


