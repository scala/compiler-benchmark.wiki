# BIOS
IRC, Adriaan did
  - Load "optimized defaults"
  - Disable Hyper-Threading
  - Disable "Turbo Mode" (Turbo Boost)

# System

```
scala@scalabench:~$ cat /etc/debian_version
8.8

scala@scalabench:~$ uname -a
Linux scalabench 3.16.0-4-amd64 #1 SMP Debian 3.16.43-2 (2017-04-30) x86_64 GNU/Linux
```

## Init System

Debian 8 [uses `systemd` by default](https://www.debian.org/releases/stable/amd64/release-notes/ch-whats-new.en.html#systemd).

  - `systemctl` to list all services
  - `systemctl status cron` to show status of a service

# Configuration

Some changes done to the system

## Allow `scala` to sudo without password

Run `sudo visudo` and added a line `scala ALL=(ALL) NOPASSWD: ALL` (https://askubuntu.com/a/147265).

## Disable `nfs`

  - `sudo systemctl disable nfs-common`
  - `sudo systemctl disable rpcbind`

## Disable `exim4`

`sudo systemctl disable exim4`

## Install git

`sudo apt-get install git`

## Install Java

Following http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html

`sudo nano /etc/apt/sources.list.d/java-webupd8team.list`, add

```
deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main
deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main
```

`apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886`

```
scala@scalabench:~$ sudo apt-get update
scala@scalabench:~$ sudo apt-get install oracle-java8-installer
```

If there are multiple versions installed, `update-alternatives --config java` can be used to select one.

## Install sbt

Following http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Linux.html

  - `sudo nano /etc/apt/sources.list.d/sbt.list`, add `deb https://dl.bintray.com/sbt/debian /`.
  - `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823`
  - `sudo apt-get install apt-transport-https` to support `apt-get update` over https
  - `sudo apt-get update`
  - `sudo apt-get install sbt`