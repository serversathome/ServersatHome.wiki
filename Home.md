recently, i decided to install a lot of apps to automate my media server. many of you have done this in the past and know the pain that is looking on youtube and various other guides to doing full automated suites. this guide was created so no one will have to feel the pain i felt for the past 5 days to get this working.

all credit goes to the [truecharts YT channel,](https://www.youtube.com/c/TrueCharts) [spacerex YT channel](https://www.youtube.com/c/SpaceRexWill), heavybullets8, [heavysetup.info](https://heavysetup.info/), [trash-guides.info](https://trash-guides.info/), [truecharts](https://truecharts.org/docs/manual/intro/), [mullvad vpn](https://mullvad.net/en/), and the other redditors who were patient with me through this process.

# A Note On Privacy

this guide was created on a virtual machine which was then destroyed. all settings, IPs, API keys, and the like no longer exist, and are therefore, unredacted for your convenience. i was never here, you never saw me.

# A Note on Piracy

i dont live in the united states. this is not a guide on how to steal things off the internet. this is a software install guide. dont break the law of the country u live in. youve been warned - the rest is on you.

# Bare Metal TrueNAS Scale

![image](https://user-images.githubusercontent.com/109609649/179783624-7b5ec771-4685-4618-8cb4-850f0d36b11a.png)
truenas scale on first boot up

this is what you will see after youve booted truenas scale for the first time. we have some work to do on the hypervisor before we install anything. please note since this is on a VM my resources are limited; your number will be much bigger than mine.

click on Storage -> Create Pool, then build a pool from your existing hard drives. please use raid1 or raidz1/2. dont use raid 0 or the second your hard drives have an issue your whole server will crash and be irreparable. youve been warned. since this is a VM, i will not be following my own advice, but this is ok bc this is just a guide.

i have named my pool "tank" so all instructions from this point forward where you see the name "tank" replace it with whatever u named your pool.

![image](https://user-images.githubusercontent.com/109609649/179784291-185b763c-460d-480a-9584-38483a47bdc1.png)
my new pool, tank

now, lets add some apps. click on Apps and when it asks you where to put them, choose your new pool, which is most likely your only option. at the top, navigate to Manage Catalogs and click the Add Catalog button. make your screen look like the screenshot below [https://truecharts.org/docs/manual/SCALE%20Apps/Quick-Start%20Guides/Adding-TrueCharts]:

![image](https://user-images.githubusercontent.com/109609649/179784381-ca011c2f-99a6-44e8-8458-23cc12b7b331.png)
adding the truecharts catalog


truenas will now update itself. its going to take awhile. like 5+ minutes awhile. give it time.

while its doing that, we are going to create some datasets (fancy name for folders within the truenas server). click on Storage, and at the end of the row where our tank pool is listed, you will see three vertical dots. click them, then click Add Dataset. name the dataset "qbit" and change the Case Sensitivity to Insensitive.

![image](https://user-images.githubusercontent.com/109609649/179784447-03d82db4-0c64-4311-825c-c0040e8689f2.png)
our first dataset

now add two more datasets named "tv" and "movies" both using the Insensitive setting just like above. remember to click on the three dots next to Tank each time.

we also need to add a sub-folder to our qbit dataset. this is done through the command line. dont panic. navigate to System Settings -> Shell. copy and paste the line below into the shell (to paste into the shell after copying the line, hit Shift+Insert):

    mkdir /mnt/tank/qbit/torrents

remember, my pool is names tank. if yours is something else, you need to replace "tank" in the above line with the name of your pool.


![image](https://user-images.githubusercontent.com/109609649/179784526-3b2228de-64be-4a16-adad-36a45eaf2cef.png)
it should now look like this

# Overview

a full arr suite is composed of many apps that all talk to each other to automate your life. this is what they are and what they do

    Prowlarr - this keeps track of indexers (sites that search for content) and manages their settings to pass them along to other apps

    Radarr - app for managing movies

    Sonarr - app for managing tv shows

    Unpackerr - while not an official arr, still super useful for when you get .rar content and need it to be unzipped/unpacked

    qBittorrent - download client for torrents

    Emby/Plex/Jellyfin - media servers so u can watch your stuff on multiple devices

    Traefik - a reverse proxy, so you can be anywhere and access all of these things outside your home network

    Flaresolverr - an app that helps us get to indexers which are protected by cloudflare

# Prowlarr

lets add our first app. navigate to Apps -> Available Applications, then type prowlarr in the search box. click the Install button. name the application prowlarr and keep clicking next without changing any settings. if we navigate back to Installed Applications we can see prowlarr being installed:


![image](https://user-images.githubusercontent.com/109609649/179784907-c9620247-6ba0-438a-bee8-b3eaa299f208.png)
our first app!

once its installed it should look like this:

![image](https://user-images.githubusercontent.com/109609649/179785116-1ae525f3-421d-4d26-a325-c99e282fd20d.png)
successfully up and running

click Open. your screen should look like this:

![image](https://user-images.githubusercontent.com/109609649/179785047-ac576cc9-705d-4fd7-93f0-5b3ad0b8aabf.png)

from here, we want to add indexers. i cant help you with this, since this is where many people start doing illegal things. when it comes to this step, youtube is your friend. later, we also need to add a download client and link this software to other apps. so we'll come back here later to do all of that.

# qBittorrent

next, lets add our download client, abbreviated qbit from here on. just like prowlarr, navigate to Apps -> Available Applications, search for qbittorrent, and install. we need to change some things during the install, so pay attention!

![image](https://user-images.githubusercontent.com/109609649/179785393-7b134e29-5c35-4ea8-9bb4-d78844235851.png)
you will see two options; we want the one on the right that comes from truecharts and has the yellow label

name the application "qbittorrent" and click Next until you reach step 4, Storage and Persistence. this is where we need to give qbit access to the dataset we created earlier. you see, all of these apps are actually containers, which function like tiny digital islands. they cant see anything outside themselves and we have to allow them some access to the outside world. click Add on the Configure Additional App Storage line and add our qbit dataset like so:

![image](https://user-images.githubusercontent.com/109609649/179785469-4b57202c-35ed-49c3-b7d5-c72e4e10fd49.png)
make yours look like this

click all the way through without changing anything else and click Save at the bottom.

Now open qbit. youll get this screen:

![image](https://user-images.githubusercontent.com/109609649/179785529-69fd9d63-11c6-40bf-a8be-686520cd377b.png)
dont worry, you did everything right

highlight the ip address in the search bar and hit enter.


![image](https://user-images.githubusercontent.com/109609649/179785593-da7b695d-39b3-488d-9ca6-efa6d5b0fe5d.png)
now it looks like this

the user name is admin and the password is adminadmin. click on the cog icon or click Tools -> Options in the tool bar. make your tabs look like this (if its not pictured, it is unchanged):


![image](https://user-images.githubusercontent.com/109609649/179785738-0a36ccce-b0a3-48bd-aae0-3749502ff16c.png)
downloads tab redirecting all our downloads to our qbit folder and all the other stuff to /qbit/torrents

![image](https://user-images.githubusercontent.com/109609649/179785800-177fddfa-10f0-4af7-909c-76fa0528c1f9.png)
uncheck these boxes


![image](https://user-images.githubusercontent.com/109609649/179785849-b7c4b042-f648-4d48-89b8-8b01cee523e9.png)
uncheck the Torrent Queuing option

![image](https://user-images.githubusercontent.com/109609649/179786346-c6fbf9a9-8d76-406a-ac1f-8305fd3a3325.png)
add the option to reannounce upon port change

remember to click Save at the bottom after changing these settings.

# Radarr

lets get our first automation app. repeat the steps above to install the radarr app. name the app "radarr" and click to step 5: Storage and Persistence. we need to add two datasets this time: qbit and movies, like below (that neabs we need to click the Add button twice):


![image](https://user-images.githubusercontent.com/109609649/179786409-893a9638-4352-42f6-a344-ea22e1cec9f4.png)
doing a double dataset mount so radarr can see our qbit and movies folder at the same time

click all the way through and Save without changing anything else.

open radarr and you should be greeted with this screen:


![image](https://user-images.githubusercontent.com/109609649/179786485-3b8a0013-42c9-4303-bd5d-451a7eeda3eb.png)
good job so far!

we need to do a few things. first, lets connect qbit. navigate to Settings -> Download Clients and hit the big "+" icon. select qBittorrent from the bottom right:


![image](https://user-images.githubusercontent.com/109609649/179786534-7dccf915-89f6-4eee-bd6b-6d3925cdba19.png)
you need to make yours look kinda like mine.

![image](https://user-images.githubusercontent.com/109609649/179786604-8afc3136-762c-4736-9133-3626de3efca5.png)

lets note a few changes. under Host you need to type the IP you see on your URL bar on your internet browser, not the once i typed in. the Port should be the qbit port, which should be 10095 if u followed along so far without changing anything during the qbit install. remember the username from before is admin and the password is adminadmin unless u changed it. leave everything else the same. click Test, then when you get the green check click Save.
