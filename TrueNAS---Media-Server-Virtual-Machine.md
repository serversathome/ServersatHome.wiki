**LAST UPDATED 8/31/23**

Many people prefer not to run apps on the bare metal TrueNAS server, and thats fine. I totally get it. Using your TrueNAS as just a NAS and using NFS shares to mount into a VM is just as good (if not better) a solution to hosting a media suite. In order to do that, I have automated the process as much as I could for the end user. This involves the use of scripts to automatically setup an Ubuntu Server VM and configure an *arr stack through Portainer.

# A Note On Privacy

This guide was created on a virtual machine which was then destroyed. All settings, IPs, API keys, and the like no longer exist, and are therefore, unredacted for your convenience.

# A Note on Piracy

I don't live in the United States. This is not a guide on how to steal things off the internet; this is a software install guide. Don't break the law of the country you live in. You've been warned - the rest is on you.

# Starting Points

Its possible to use the script as a standalone. Thats not the intention, so I'll talk about what to modify and where if that is your use-case. If you are running this to interact with TrueNAS Scale, the first thing you should do is configure your TrueNAS like this before you move forward. _**Do not skip these steps otherwise things won't work!**_
1. [Configs Dataset](https://github.com/imjustleaving/trueNAS/wiki/A-Guide-to-go-from-a-bare-metal-TrueNAS-Scale-install-to-a-Fully-Automated-Media-Server#hostpath-config-storage)
2. [Bare Metal TrueNAS Scale](https://github.com/imjustleaving/trueNAS/wiki/A-Guide-to-go-from-a-bare-metal-TrueNAS-Scale-install-to-a-Fully-Automated-Media-Server#bare-metal-truenas-scale)

# Building a Bridge

Before we setup the VM, we have to build a network bridge. This is necessary because without it, our VM won't be able to see anything on our TrueNAS host. Follow the docs [here](https://www.truenas.com/docs/scale/scaletutorials/network/interfaces/settingupbridge/).

# Getting the ISO

I used Ubuntu, but you can use anything you want which is Debian based. Find the downloadable ISO [here](https://ubuntu.com/download/server) and save it to a location in your TrueNAS pool.

# Setting Up the VM

For this VM, I will be using Ubuntu Server. My recommendation is to use the latest version. On TrueNAS Scale (screenshots are from v. 22.12.3.3), go to the **Virtualization** tab and click the blue button on the top right to **Add**. Make your settings look like mine.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/40aa9b26-0e9c-4dd8-a8f5-190d7b2d3be1)

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/71e63a86-8b8a-4d81-8c61-c31116966766)

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/af64dbbc-5c0f-43e4-a8b7-f13a531b64e6)

Pick a zvol location which is preferably on an SSD. Putting this on spin drives will make it feel _really_ slow.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/b3c2f5b9-86c2-41e8-9817-fb0d38fe8bd7)

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/67f00237-30b8-428e-bc77-57200898caa1)

Click through the rest of the options without saving and you're done!

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/ae5182d3-2cbd-440e-9a62-55eaf46ff66b)

Now you should see this. Click the slider to start the VM, then expand the box by clicking on the down arrow on the right (if you haven't already) and click **Display** to enter into the console. Allow the pop-up in your browser.

Install Ubuntu however you like - I wont be covering how to do that here. If you have never done it before, basically just follow the steps without changing any of the default options. Remember the username and password you choose as we will need that later.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/466f6011-871a-4135-99f1-0543b0d03dc0)

Once you get to this screen, go back to the TrueNAS page, **Power-Off** the VM, click **Devices**, then find the 3 dots at the end of the line which says **CDROM** and delete that device. Then go back to the **Virtualization** tab and **Restart** the VM.

Click Display again. You may need to hit enter to see the Login prompt. Enter the username and password you chose, and you should see the Ubuntu Server Prompt.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/61043241-e0e8-42c8-ae84-007dc5af9c66)

Enter the command `ip a` and note the IP address your machine has been assigned.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/f54d0b5e-a303-41af-9eea-6261541f63d4)

# Automatic Install

Now its time for the automation. Script 1 is going to completely setup your new VM by doing some things:
* updating the VM
* installing a webgui front end for server management called Webmin
* installing Docker
* installing Portainer
* creating a user and group called "apps" so the TrueNAS permissions work
* installing the package to mount an NFS share
* mount your TrueNAS server to /mnt as well as adding an entry to fstab so it will survive restarts
* creates a local directory structure in case you want to use this as a standalone 
* creates a Docker network for all the apps
* installs the jq package for the next script

It then will deploy the following conatiners:
* emby
* flaresolverr
* jellyseerr
* prowlarr
* qbittorrent (with VPN and vuetorrent UI)
* radarr
* recyclarr
* sonarr
* watchtower
* unpackerr

After, it will configure the containers to talk to each other. The script does most of that for you, but it can't do everything. For example, you will have to setup Emby and Jellyseerr on your own. YouTube will help with that. What this script _will do_ is:
* qBittorrent - uses your wireguard.conf file for the automatic configuration of the VPN, changes settings to enable vuetorrent webui, removes all speed limits and max simultaneous downloads, binds qbit to the wg0 network interface
* Prowlarr - add radarr/sonarr to the apps list, adds your discord webhook, adds qbittorrent as the download client
* Radarr - sets the root folder, adds your discord webhook, adds qbittorrent as the download client, sets up profiles for recyclarr
* Sonarr - sets the root folder, adds your discord webhook, adds qbittorrent as the download client, sets up profiles for recyclarr
* Recyclarr - copies all the current download profiles into a config file and syncs Sonarr and Radarr to them

Open a terminal and ssh into the new Ubuntu Server VM (`ssh {username}@{IP address}`). Type **yes** when prompted to connect for the first time, then enter your password. Next, switch the root user by typing `sudo su` then entering your password again. 

Now we want to create a file by typing `touch step1.sh`

Next we need to make the script executable by running the following command `chmod +x step1.sh`

Next we want to open a text editor by typing `nano step1.sh` and pasting all of the contents from [here](https://raw.githubusercontent.com/imjustleaving/trueNAS/main/step1.sh) into the window (to paste, use Ctrl+Ins).

## Variables

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/e69040c4-eac6-49e3-9bea-11dc2c0f82a4)

Now we need to change some things in the script. You will need to type values into these lines to tell the script some specific details about your setup. Each variables is described below.

* TRUENAS_IP - This is the IP of TrueNAS (or any machine) you want to mount as an NFS share. Enter the IP in the format _192.168.1.10_. If you don't want to mount this machine to TrueNAS, leave this section blank.
* POOL_NAME - This is the name of the directory to mount into the server. The format is _/mnt/directory_. For example, if you named your TrueNAS pool "tank", the entry would be _/mnt/tank_. If you don't want to mount this machine to TrueNAS, leave this section blank.
* DISCORD_WEBHOOK - To allow all of the apps to talk to you (assuming you have discord setup [which is outside the scope of this guide]) enter your discord webhook here and it will be added to unpackerr, radarr, sonarr, and prowlarr. If you don't have this, just leave it blank. You will see errors when the script runs if its blank, but its no big deal. Everything will still be setup correctly sans webhooks.
* wireguard_conf - You need a VPN to deploy qBit. This setup is for one which uses wireguard. Download the conf file from your VPN provider and copy the lines for PrivateKey, Address, PublicKey, and Endpoint into the file. Leave everything else alone. Do not copy an IPv6 info into the file or any other lines from your conf file. 

To save your changes and exit, type _Ctrl+X_, then _y_, then _Enter_.

## Running the Script

To run the script, enter `./script1.sh`

If you get a window like this, put a star in the brackets by hitting the spacebar then click OK to move on:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/ed7b8bb1-e205-4e51-963e-430aad2e4708)





![image](https://github.com/imjustleaving/trueNAS/assets/109609649/eb6a30f1-17f8-436a-847f-dccbabeb258f)





We want to repeat the steps from Script 1 to create a file called step2.sh and copy the script from [here](https://raw.githubusercontent.com/imjustleaving/trueNAS/main/step2.sh) into the file.

As usual, this script needs some modification from you. 
* the base_directory is where the mount point is for TrueNAS. For example, if the name of the TrueNAS pool you want to use is called "tank" the value for this field would be "/mnt/tank". To use this as a standalone, leave the space between the quotes blank.
* DISCORD_WEBHOOK is where you paste the webhook for your integration. If you don't have one of these, leave the space between the quotes blank.
* You must add values into the wireguard configuration file otherwise qBittorrent will fail to start. This is by design. Simply copy the values into the blank spaces I left, leaving out all the IPv6 values and leaving the DNS set at 1.1.1.1

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/71371206-6ec6-4b62-aa68-c51d95197914)

## Stop Points for Recyclarr

Recyclarr was a huge pain. It would not accept commands from the script to be automated, so you will have to do some things. During the script, you will see a line which says: 

Shell into recyclarr and enter the command 'recyclarr config create'
Press Enter when completed...

When you see this, go to Portainer and click this icon next to the Recyclarr container:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/fde3ad8f-3733-4691-bc1d-de9a64d2d497)

Then click the blue button that says **Connect**:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/06774a05-0857-48f9-a2f3-1a92518d7b09)

Now simply follow the instructions to type `recyclarr config create` into the terminal.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/db10ca6e-43b5-4887-a2f1-d34d4fdc28fd)

If you receive this error, ignore it and move onto the next step.

Enter the last two commands to sync radarr and sonarr.

# Done!

You still have to setup Emby and Jellyseerr, but those aren't hard since all the paths and API keys are setup.

In order to make Unpackerr work, you have to go back to Portainer and edit the stack you created adding the newly generated API keys for Radarr and Sonarr all the way at the bottom where it says "UN_SONARR_0_API_KEY=" and "UN_RADARR_0_API_KEY=".

In Emby, when it asks for the paths for your movie and tv folders, they are simply /media/movies and /media/tv. 
In Jellyseerr, the server address for radarr is "radarr" and "sonarr" for sonarr. Do no change the ports. The API keys are listed at end of the script output for your convenience. 

# Bugs

This script isn't perfect. As of now, these are the current bugs:
* in Prowlarr, the discord webhook isn't being added properly. 
* in Sonarr/Radarr despite the fact that Recyclarr is syncing the profiles, you will still need to set the option to allow upgrades in the Quality Profiles and set the Upgrade Until Custom score to something like 99999. Also set the Media Management > File Management > Propers and Repacks to Do Not Prefer (make sure you are showing the advanced options).
* I consider the fact that I am not smart enough to automate the Emby and Jellyseerr install a bug
* I'm also a little mad that for the life of me I cannot get Recyclarr to accept commands from the script, necessitating the pause points to shell into the container from Portainer. 

If you find anything I haven't listed, please open up a Issue.