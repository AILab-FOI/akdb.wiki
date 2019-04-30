Windows 10 introduced `Windows Subsystem for Linux (WSL)` in 2016, which enables running instances of Linux distributions on Windows. Running instances can use their file system (hosted on the Windows partition) or they can access existing Windows files, that can make some things easier.

# Enabling and configuring WSL

**Prerequisites**:
* Windows 10 version 1703 (April 2018 update) or later (May 2019 update (1903) recommended, it has a lot of console improvements, especially for WSL).
* about 500MB of disk space
* administrator rights (for installation)

## Step 1

![Step 1](https://i.imgur.com/k7MEGsx.png)

Click on the search button, search box or press the Windows key and start typing; search for _**turn windows**_, you should see and click on **Turn Windows features on or off**.

## Step 2

![Step 2](https://i.imgur.com/WOJAKBH.png)

In the list that appears scroll down until you find **Windows Subsystem for Linux**. ☑ Check it and click OK. Wait for the feature to be enabled and after it finishes restart your computer.

## Step 3

![Step 3](https://i.imgur.com/4KRitHC.jpg)

Open the **Microsoft Store** app and in the search box type `linux`. Select _Run Linux on Windows_.

## Step 4

![Step 4.1](https://i.imgur.com/wNFb1aq.png)

Pick a distribution and click **Get**. Wait for everything to install (download should be about 200-250MB).

![Step 4.2](https://i.imgur.com/wWJZU9C.png)

## Step 5

![Step 5.1](https://i.imgur.com/NY50InB.png)

Open _PowerShell_ as an administrator. Depending on the distribution type in a command to initialize the distro, eg. `ubuntu` for Ubuntu or `opensuse-42` for openSUSE.

![Step 5.2](https://i.imgur.com/L84DM0M.png)

During the installation you will be asked for a username and password, seperate from your Windows credentials. Make sure to remember them.

## Step 6

![Step 6](https://i.imgur.com/aCDLb67.png)

You can now run Linux on your Windows device! _Hooray!_

After you close the PowerShell window, you can bring back the Linux terminal by typing `bash` in the search bar or by shift-right clicking in File Explorer then clicking on _Open Linux shell here_, which will launch a bash shell with the location set to the current folder.

![Shift-RClick in File Explorer](https://i.imgur.com/JS02DUb.png) 

# Configuring everything for AKDB

For the rest of the configuration just follow the AKDB guide for Linux. You might need to install some dependencies like _LaTeX_ for everything to work without warnings or errors.