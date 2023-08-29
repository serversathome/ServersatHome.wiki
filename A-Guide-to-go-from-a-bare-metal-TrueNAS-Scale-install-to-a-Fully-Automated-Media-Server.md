**LAST UPDATED 8/29/23**

recently, i decided to install a lot of apps to automate my media server. many of you have done this in the past and know the pain that is looking on youtube and various other guides to doing full automated suites. this guide was created so no one will have to feel the pain i felt for the past 5 days to get this working.

# A Huge Thank-You

all credit goes to the [truecharts YT channel,](https://www.youtube.com/c/TrueCharts) [heavybullets8](https://www.reddit.com/user/heavybullets8/), [heavysetup.info](https://heavysetup.info/), [trash-guides.info](https://trash-guides.info/), [truecharts](https://truecharts.org/docs/manual/intro/), [mullvad vpn](https://mullvad.net/en/), and the other redditors who were patient with me through this process.

# A Note On Privacy

this guide was created on a virtual machine which was then destroyed. all settings, IPs, API keys, and the like no longer exist, and are therefore, unredacted for your convenience. i was never here, you never saw me.

# A Note on Piracy

i dont live in the united states. this is not a guide on how to steal things off the internet. this is a software install guide. dont break the law of the country u live in. youve been warned - the rest is on you.

# Bluefin 22.12

this guide was originally created for Angelfish 22.04 so the screens will look _slightly_ different, but rest assured, everything is still the same in terms of setup and functionality. i just didnt feel like recapturing 50 screenshots.

some notes on specific changes:
* pvc (simple) and hostpath (simple) have been deprecated in favor of just pvc and hostpath.
* the install screen used to be separated into sections, which have now since been eliminated. everything is on one long-scroll screen now.
* if you want to share a folder which is also a mount-point in an app, be sure to go to **Apps** > **Settings** > **Advanced Settings** and uncheck "Enable Host Path Validation Safety Checks"
* "Simple" networking has been deprecated in favor of "Load Balancer (expose ports)"

# Hostpath Config Storage

there has been a recent change in the latest updates which allows for hostpath configuration storage which was not available when i first made this guide. had it been available, i would have used it for all the apps. its optional, so i put it up here, but i **highly** recommend it. 

the tl;dr is hostpath config storage stores all the settings of the apps in a folder. if you dont have this setup and you need to uninstall and reinstall an app (this _will_ happen to u at some point - i promise), if you point it at the folder with the config file in it, the app will look just like it did before the uninstall. if you dont have this, you will have to setup the app from square 1 again. trust me, _you want to use this feature._

to set this up, i recommend using separate nested datasets so you can snapshot them individually in case you need to roll 1 back. this sounds complicated, but is simple to do. first, use the **Add Dataset** button to add a series of datasets into your main pool, Tank.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/0254f3a3-fce2-4fbe-bbc4-a54ce2e515ec)

it should look like this when you are done:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/4f3ac093-7940-4cc5-983a-e208d01d038e)

notice i have one dataset under the "configs" dataset for each app i have installed. make yours look like mine. 

when installing an app, scrolling down to the **Storage and Persistance** settings section, make yours look like mine:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/7808071e-91ec-465d-8b03-96a77a77e76e)

sometimes the automatic permissions part doesnt work, in which case, set them manually by clicking the dataset name then scrolling down in the right pane until you reach the **Permissions** section, then click the **Edit** button.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/bfc587a2-503d-4c82-99f8-1e4f9dae33fc)

make yours look like this and then click **Save**.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/0fd20314-c66b-4d2b-a271-7b47fed2f04d)


# Overview Map

this is what we will be building. adding content to your library flows from the top down. watching content from the bottom up. 

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/ed233502-e60c-4967-aecd-734992e9cd71)

# Bare Metal TrueNAS Scale

![image](https://user-images.githubusercontent.com/109609649/179783624-7b5ec771-4685-4618-8cb4-850f0d36b11a.png)
truenas scale on first boot up

this is what you will see after youve booted truenas scale for the first time. we have some work to do on the hypervisor before we install anything. please note since this is on a VM my resources are limited; your numbers will be much bigger than mine.

## Adding Storage

click on **Storage** -> **Create Pool**, then build a pool from your existing hard drives. please use raid1 or raidz1/2. dont use raid 0 or the second your hard drives have an issue your whole server will crash and be irreparable. youve been warned. since this is a VM, i will not be following my own advice, but thats ok bc this is just a guide.

i have named my pool "tank" so all instructions from this point forward where you see the name "tank" replace it with whatever u named your pool.

![image](https://user-images.githubusercontent.com/109609649/179784291-185b763c-460d-480a-9584-38483a47bdc1.png)
my new pool, tank

## Adding App Catalogues 

now, lets add some apps. click on **Apps** and when it asks you where to put them, choose your new pool, which is most likely your only option. at the top, navigate to **Manage Catalogs** and click the **Add Catalog** button. make your screen look like the screenshot below (from [truecharts](https://truecharts.org/docs/manual/guides/Adding-TrueCharts)):

![image](https://user-images.githubusercontent.com/109609649/179784381-ca011c2f-99a6-44e8-8458-23cc12b7b331.png)
adding the truecharts catalog


truenas will now update itself.

## Datasets

after this, we are going to create some datasets (fancy name for folders within the truenas server). click on **Storage**, and at the end of the row where our tank pool is listed, you will see three vertical dots. click them, then click **Add Dataset**. name the dataset "qbit" and change the **Case Sensitivity** to **Insensitive**.

![image](https://user-images.githubusercontent.com/109609649/179784447-03d82db4-0c64-4311-825c-c0040e8689f2.png)
our first dataset

now add two more datasets named "tv" and "movies" both using the Insensitive setting just like above. remember to click on the three dots next to Tank each time.

we also need to add a sub-folder to our qbit dataset. this is done through the command line. dont panic. navigate to **System Settings** -> **Shell**. copy and paste the line below into the shell (to paste into the shell after copying the line, hit Shift+Insert):

    mkdir /mnt/tank/qbit/torrents

remember, my pool is named tank. if yours is something else, you need to replace "tank" in the above line with the name of your pool.


![image](https://user-images.githubusercontent.com/109609649/179784526-3b2228de-64be-4a16-adad-36a45eaf2cef.png)
it should now look like this

## Heavyscript

since we are going to add a lot of apps and we want to automate, we are going to install a tool which will keep our apps up to date without us having to update each one by hand. [heavyscript](https://github.com/Heavybullets8/heavy_script) is the go-to for this. we are going to go into the shell once more, and simply copy+paste (remember, _shift_+_insert_) this line:

`curl -s https://raw.githubusercontent.com/Heavybullets8/heavy_script/main/functions/deploy.sh | bash && source "$HOME/.bashrc" 2>/dev/null && source "$HOME/.zshrc" 2>/dev/null`

now, navigate to **System Settings** -> **Advanced** -> **Cron Jobs**, and click the **Add** button. a warning box will pop up, click **Close** to continue. name the script whatever you want, and make sure its runs as **root**. copy and paste the line from below and enter it in the **Command** line:

`bash /root/heavy_script/heavy_script.sh update`

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/5ec2216b-6b10-4dbd-b9f4-9cba5682decd)

make yours look like this, but dont worry about changing the schedule. i just did that for fun.

now go to the [github page for heavyscript](https://github.com/Heavybullets8/heavy_script) to learn how to edit the config file. a screenshot of mine is below for an example of the options i turn on:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/59b2b18b-56eb-4fd9-98c8-6841a65e272a)

to edit yours, enter this command into the shell:

`nano /root/heavy_script/config.ini`

to save and exit, hit **ctrl+x**, then **y**, then **enter** and youre done.

## Sysctls

we need to add some system controls in for logging and networking. go to **System Settings** > **Advanced** > **Sysctl** box > and click **Add**. ignore the warning when it pops up.

add the following into the panel on the right (format is variable = value):

* fs.inotify.max_user_watches = 524288
* fs.inotify.max_user_instances = 512
* net.ipv4.ip_forward = 1
* net.ipv4.conf.all.src_valid_mark = 1

# Overview

a full arr suite is composed of many apps that all talk to each other to automate your life. this is what they are and what they do

* Prowlarr - this keeps track of indexers (sites that search for content) and manages their settings to pass them along to other apps

* Radarr - app for managing movies

* Sonarr - app for managing tv shows

* Unpackerr - while not an official arr, still super useful for when you get .rar content and need it to be unzipped/unpacked

* qBittorrent - download client for torrents

* Emby/Plex/Jellyfin - media servers so u can watch your stuff on multiple devices

* Traefik - a reverse proxy, so you can be anywhere and access all of these things outside your home network

* Flaresolverr - an app that helps us get to indexers which are protected by cloudflare

* Jellyseerr - a single interface for both radarr/sonarr which also does recommendations

* Recyclarr - a command line tool to sync TrashGuides to Radarr/Sonarr

# Inside a VM vs Bare Metal

Due to many breaking changes and the complexity of TrueNAS in some places, some people prefer to run all of these containers from a virtual machine. Instructions on how to do that are found [here](https://github.com/imjustleaving/trueNAS/wiki/TrueNAS---Media-Server-Virtual-Machine). 

# Prowlarr

lets add our first app. navigate to **Apps** -> **Available Applications**, then type prowlarr in the search box. click the **Install** button. name the application prowlarr and keep clicking next without changing any settings. if we navigate back to **Installed Applications** we can see prowlarr being installed:


![image](https://user-images.githubusercontent.com/109609649/179784907-c9620247-6ba0-438a-bee8-b3eaa299f208.png)
our first app!

once its installed it should look like this:

![image](https://user-images.githubusercontent.com/109609649/179785116-1ae525f3-421d-4d26-a325-c99e282fd20d.png)
successfully up and running

click **Open**. your screen should look like this:

![image](https://user-images.githubusercontent.com/109609649/179785047-ac576cc9-705d-4fd7-93f0-5b3ad0b8aabf.png)

from here, we want to add indexers. i cant help you with this, since this is where many people start doing illegal things. when it comes to this step, youtube is your friend. later, we also need to add a download client and link this software to other apps. so we'll come back here later to do all of that.

# qBittorrent

next, lets add our download client, abbreviated qbit from here on. just like prowlarr, navigate to **Apps** -> **Available Applications**, search for qbittorrent, and install. we need to change some things during the install, so pay attention!

![image](https://user-images.githubusercontent.com/109609649/179785393-7b134e29-5c35-4ea8-9bb4-d78844235851.png)
you will see two options; we want the one on the right that comes from truecharts and has the yellow label

name the application "qbittorrent" and click **Next** until you reach step 4, **Storage and Persistence**. this is where we need to give qbit access to the dataset we created earlier. you see, all of these apps are actually containers, which function like tiny digital islands. they cant see anything outside themselves and we have to allow them some access to the outside world. click **Add** on the **Configure Additional App Storage** line and add our qbit dataset like so:

![image](https://user-images.githubusercontent.com/109609649/179785469-4b57202c-35ed-49c3-b7d5-c72e4e10fd49.png)
make yours look like this

click all the way through without changing anything else and click **Save** at the bottom.

Now open qbit. youll get this screen:

![image](https://user-images.githubusercontent.com/109609649/179785529-69fd9d63-11c6-40bf-a8be-686520cd377b.png)
dont worry, you did everything right

highlight the ip address in the search bar and hit enter.


![image](https://user-images.githubusercontent.com/109609649/179785593-da7b695d-39b3-488d-9ca6-efa6d5b0fe5d.png)
now it looks like this

the user name is _admin_ and the password is _adminadmin_. click on the cog icon or click **Tools** -> **Options** in the tool bar. make your tabs look like this (if its not pictured, it is unchanged):


![image](https://user-images.githubusercontent.com/109609649/179785738-0a36ccce-b0a3-48bd-aae0-3749502ff16c.png)
downloads tab redirecting all our downloads to our qbit folder and all the other stuff to /qbit/torrents

![image](https://user-images.githubusercontent.com/109609649/179785800-177fddfa-10f0-4af7-909c-76fa0528c1f9.png)
uncheck these boxes


![image](https://user-images.githubusercontent.com/109609649/179785849-b7c4b042-f648-4d48-89b8-8b01cee523e9.png)
uncheck the Torrent Queuing option

![image](https://user-images.githubusercontent.com/109609649/179786346-c6fbf9a9-8d76-406a-ac1f-8305fd3a3325.png)
add the option to reannounce upon port change

remember to click **Save** at the bottom after changing these settings.

# Radarr

lets get our first automation app. repeat the steps above to install the radarr app. name the app "radarr" and click to step 5: **Storage and Persistence**. we need to add two datasets this time: qbit and movies, like below (that means we need to click the Add button twice):


![image](https://user-images.githubusercontent.com/109609649/179786409-893a9638-4352-42f6-a344-ea22e1cec9f4.png)
doing a double dataset mount so radarr can see our qbit and movies folder at the same time

click all the way through and **Save** without changing anything else.

open radarr and you should be greeted with this screen:


![image](https://user-images.githubusercontent.com/109609649/179786485-3b8a0013-42c9-4303-bd5d-451a7eeda3eb.png)
good job so far!

we need to do a few things. first, lets connect qbit. navigate to **Settings** -> **Download Clients** and hit the big "+" icon. select qBittorrent from the bottom right:


![image](https://user-images.githubusercontent.com/109609649/179786534-7dccf915-89f6-4eee-bd6b-6d3925cdba19.png)
you need to make yours look kinda like mine.

![image](https://user-images.githubusercontent.com/109609649/179786604-8afc3136-762c-4736-9133-3626de3efca5.png)

lets note a few changes. under Host you need to type the IP you see on your URL bar on your internet browser, not the one i typed in. the Port should be the qbit port, which should be 10095 if u followed along so far without changing anything during the qbit install. remember the username from before is _admin_ and the password is _adminadmin_ unless u changed it. leave everything else the same. click **Test**, then when you get the green check click **Save**.

we should now see this:

![image](https://user-images.githubusercontent.com/109609649/179787138-966f7d0a-0ae2-409b-8550-29eec261eec3.png)
its all good so far

to make radarr and prowlarr talk to eachother, we need to do one more thing. open prowlarr in a new tab and navigate to **Settings** -> **Apps** and click the + symbol under Applications.


![image](https://user-images.githubusercontent.com/109609649/179787232-b890f449-487c-4615-bc6b-a0f53fd00e14.png)
select radarr

make your screen look like mine, changing the IP to whatever your IP is but leave the numbers at the end the same!! those are the port numbers (the ones after the : ) and need to stay the same. so your line should read something like "http://{your IP address}:9696" for the Prowlarr Server.

to get the ApiKey we need to go to the tab with radarr open and navigate to **Settings** -> **General** and look under the **Security** heading for the api key. the copy button is the one to the left of the red button that looks like two pieces of paper stacked on top of eachother.

![image](https://user-images.githubusercontent.com/109609649/179787282-97ad4203-fe9c-4fd9-88c4-ce12d7a965ec.png)
copy the api key and paste it in prowlarr


![image](https://user-images.githubusercontent.com/109609649/179787322-2cbd7247-56c9-46cc-96d1-f4c874e67b75.png)
make it look like this, only with your IP and ApiKey

click **Test** then when u get the green check, click **Save**. now go back to radarr.

to allow radarr to see our movies folder, navigate to **Settings** -> **Media Management** then look for root folders at the bottom and click **Add Root Folder** and select the "movies" folder from the list. also check the box at the top to allow radarr to rename your movies:

![image](https://user-images.githubusercontent.com/109609649/179787488-323cd048-18b5-45f0-be00-1c3b69c1cb25.png)
adding our movies folder and auto-renaming our downloads

there are some changes we are going to want to make inside radarr to ensure we only get good quality material. navigate to **Settings** -> **Custom Formats**. we need to create some custom formats as shown by [Trash Guides](https://trash-guides.info/Radarr/Radarr-import-custom-formats/). im going to show you some of mine, which (for my 1080p profile) only downloads x264/h264 and prefers freeleech.


![image](https://user-images.githubusercontent.com/109609649/179787534-44074835-57b6-48de-8577-a10bf91f05f0.png)
the first box eliminates dolby vision bc it will look green on your tv if u dont have dolby vision; the second prioritizes freeleech releases; the third prefers x264 encodes to guarantee compatibility on most devices; the fourth blocks x265 from being downloaded at all

to do this, click the + icon in **Custom Formats**, then **Import** in the bottom left corner. youll get a box asking you to copy and paste some stuff in it, like this:


![image](https://user-images.githubusercontent.com/109609649/179787929-aa77dbf5-e497-4010-89d5-8155c29fff8b.png)
youre in the right spot; copy and paste here

to get the formats i have shown above, go [here](https://trash-guides.info/Radarr/Radarr-collection-of-custom-formats/#unwanted) and copy the JSON to the import box in radarr:


![image](https://user-images.githubusercontent.com/109609649/179787976-3dee6994-6e52-4049-9ac8-25d742f7b3d8.png)
this is to eliminate the x265 from downloads

youll want to add your own stuff. i recommend what ive added on mine. dont go crazy or youll have a hard time finding releases that meet all your criteria. the previous link to trashguides has lots of other custom formats to choose from. add the ones you want like we just did to eliminate x265.

now we need to apply our custom formats to our profiles. navigate to **Profiles** -> **1080p-HD** and make yours look like mine:


![image](https://user-images.githubusercontent.com/109609649/179788116-96b4ed18-bb4c-4a66-bb66-de773503b4f6.png)

the scoring system is necessary to determine whats important for radarr to look for. by giving DV (WEBDL) a score of -10000 im telling radar i _really_ dont want that format. giving a positive score to x264 and FreeLeech tells radar to look for those most of all. leaving the minimum custom set to 0 tells radarr that while i prefer x264 and freeleech, if those arent available take whatever u can find that _isnt_ DV or x265 (which would drop the score below 0 and therefore below the threshold for downloading).

these settings only apply to 1080p since 4k encodes in x265. this is my Ultra-HD profile:


![image](https://user-images.githubusercontent.com/109609649/179788174-783c6603-257d-4922-973c-1e5c3e026f70.png)
notice how x265 and x264 are both scored 0? it means radarr will ignore those rules since my Minimum Custom is set to 0 as well, while still prefering freeleech and eliminating DV downloads

# Sonarr

good news. the people who wrote radarr also wrote sonarr. not only does it look exactly the same, the install process is exactly the same. follow the steps for radarr above and install sonarr, then go into prowlarr and add it as an app, just like before (except this time the port for your sonarr server is 8989). also be sure to add your root folder /tv in Media Management.

unfortunately, sonarr does not have Custom Profiles. its a pretty big complaint from the community, but we make due. to filter out unwanted content in sonarr, navigate to **Settings** -> **Profiles** then look for **Release Profiles** at the bottom of the screen. click the + icon and add this line to the **Must Not Contain** (find more info [here](https://trash-guides.info/Sonarr/Sonarr-Release-Profile-RegEx/#golden-rule)):

    /^(?=.*(1080|720))(?=.*((x|h)[ ._-]?265|hevc)).*/i

it will look like this when u are done:


![image](https://user-images.githubusercontent.com/109609649/179788240-932807cc-f532-4cb7-bf4c-38c2cb171309.png)
this regex Release Profile eliminates x265 from my 1080p/720p downloads

do the same thing again by clicking the + icon and adding a Must Not Contain filter for Dolby Vision without an HDR10 fallback:

    /^(?!.*(HDR|HULU|REMUX))(?=.*\b(DV|Dovi|Dolby[- .]?Vision)\b).*/i

now it should look like this:


![image](https://user-images.githubusercontent.com/109609649/179788294-5a9f5602-97b1-4521-ab1e-75683428fe82.png)
done. we dont need to apply these to our Quality Profiles bc in sonarr thats done automatically

# Unpackerr

this software is necessary bc sometimes we get downloads which are packaged as .rar in a bunch of files with no video file at all. these are broken up that way so they can be downloaded faster and re-packaged upon completion, which breaks our full automation. no worries, navigate to Apps in our truenas and search for, then install, Unpackerr.

first, we need to pass some arguments into the container for unpackerr. the instructions on what we are doing is [here](https://github.com/davidnewhall/unpackerr#sonarr). these variables allow unpackerr to talk to sonarr and radarr. click through to step 3: **Container Configuration** and click the **Add** button six times to add Environment Variables. make yours look like mine, substituting your url and api keys:

![image](https://user-images.githubusercontent.com/109609649/179788380-0edb1cda-c43c-4f31-980e-45cbd6395a3a.png)
remember, the URL value should be your url, not mine, and the API key is copied from each app in Settings -> General -> Security -> API key

during the install we need to map the qbit dataset in step 5 **Storage and Persistence**. make it look like this, just as we did before in qbit:

![image](https://user-images.githubusercontent.com/109609649/179788413-694d7b87-35dd-4346-8b0a-38541658c9b1.png)
mapping the dataset so unpackerr can see our downloads

# Media Server

i use emby, you can use whatever you wish. navigate to Apps in truenas and search for then install emby.

![image](https://user-images.githubusercontent.com/109609649/179788483-3b539f38-9e7b-4d65-a4f2-d5beda0c2be5.png)
we want the one in the middle, from truecharts

at Step 5 **Storage and Persistence** we want to add both our movies and tv folders, like so:


![image](https://user-images.githubusercontent.com/109609649/179788537-004d9cdb-2534-49dd-830f-bf09e00a133c.png)
mounting both datasets so emby can see our media

launch emby, then set your display language, username and password, and when you get to **Setup Media Libraries**, click + New Library. Set the Content Type to match the folder (Movies for /movies and TV Shows for /tv). click on the + next to Folders and add the appropriate folder. click the green OK at the bottom and leave the rest of the settings the same. it should look like this:


![image](https://user-images.githubusercontent.com/109609649/179788581-bb9690ca-6218-4b8b-ae08-4dfa505ff5d7.png)
if u want, u can add more Movie Metadata Downloaders and Move Image Fetchers by checking all the boxes to make sure everything is tagged correctly

do the same thing for your second library for tv shows:


![image](https://user-images.githubusercontent.com/109609649/179788620-86ad4460-d04c-493c-9bc4-8ca5c3389750.png)
now it should look like this:


![image](https://user-images.githubusercontent.com/109609649/179788666-e92d632b-47ee-445b-84d6-44b1f3dd345b.png)

click through the rest of the settings leaving everything set to defaults. login with the username and password you selected and u arrive at the home screen. you will probably see a spinning blue circle in the middle of the page. to stop this from happening in the future, click the **cog wheel** in the top right corner, then **Home Screen** in the left pane, and on **Section 4** change Live TV to None.


![image](https://user-images.githubusercontent.com/109609649/179789277-e7d80f73-f866-4173-94e1-7fd5a127027a.png)
eliminate the spinning blue circle like so

now navigate to **Dashboard** on the left side pane and restart the emby server to complete the install.


![image](https://user-images.githubusercontent.com/109609649/179789333-6adaaba2-42bc-4c71-9599-70105979a817.png)
restart, close the tab, then reopen it in about a minute

now emby is up and running. to watch content on a tv in your house on your home network, download the emby app from wherever your tv gets apps from. when u start the emby app, manually add a server, dont click Emby Connect. type in the ip address of your truenas server (for me it would look like http://192.168.1.215/) and use the default port of 8096. once its connected you should see the sign-in screen with your name on it. if not, use the manual login and type the username and password you set up earlier.

# Jellyseerr

you dont exactly need jellyseerr (or overseerr if u decide to go for plex) but i love the interface and it can slightly simplify some things if this is the first time youve seen some of this software. install jellyseerr by searching for it in the **Available Apps** tabs on the **Apps** page.

we need to make 2 changes during install. the first is selecting "emby" from the drop-down box during step 3 **Container Configuration.**

![image](https://user-images.githubusercontent.com/109609649/182055319-db5e027e-40f5-4811-827a-a0080949827f.png)

next we need to mount our media folders the exact way we did before for emby on step 5 **Storage and Persistence**

![image](https://user-images.githubusercontent.com/109609649/182055441-d6ec4e52-a833-40fd-990b-5420ac7dd15f.png)

leave everything else alone and click **Next** all the way through and then click **Save.**

now, launch the app. when it prompts you to sign in, select **Sign in with emby**. enter the IP you see in the address bar when you open emby, which in our case is http://192.168.1.215:10079, and use your emby username and password to sign in. the email you use doesnt matter at all - feel free to fake it. click **Continue**.

next, click the button to **Sync Libraries** and when you get the option, slide the button for both TV and Movies then click the button for **Start Scan**, then click **Continue**.
![image](https://user-images.githubusercontent.com/109609649/182056034-17131f7a-9fa0-400f-81b6-0106daba00fb.png)

Now we need to add our servers for radarr and sonarr.
![image](https://user-images.githubusercontent.com/109609649/182056099-5648e1ba-3112-4143-bba4-986692dfc9d3.png)

first click the box for **Default Server** and leave the one for 4K server empty. that is for people who run one copy of radarr for 4k and another for 1080p content. enter a name for the server (i usually just use radarr/sonarr) and then enter its IP address. remember to go to **Settings** -> **General** in radarr/sonarr for the API key and copy and paste it over just like before.
![image](https://user-images.githubusercontent.com/109609649/182056717-be6198e8-8a31-4ca4-bd0c-24f0950edbdf.png)


after you enter the API key click **Test** to populate the boxes for Quality Profile and Root Folder. then click **Add Server** and youre done. once you add radarr and sonarr the same way.


# Its all good so far

at this point, everything is up and automated. the rest of the guide is optional for things like remote access and vpn security. add these things only if u want to. otherwise, enjoy!

# Remote Access

sometimes, u dont want to be in front of ur computer to do these things. there are 3 ways to do things from your phone/other location.

## In Your Home

if u are at home on the couch and attached to your wifi, u can simply point your phones web browser to the ip of radarr/sonarr and add stuff from there. for example, for this tutorial, my radarr was @ [192.168.1.215:7878](https://192.168.1.215:7878/). if i type that in the url bar in my phones browser, ill be taken directly to radarr and have full functionality.

## Cloudflare

**to use this you need a free cloudflare account!** i recommend this because most people dont have static ips at their house. an account is free and i bought a domain. it cost me 66 cents per month. so i think you could probably swing it. it makes life sooooo much better to have a .com which always points to my server. it also makes me feel cool.

cloudflare tunnels are easier to build (kinda) than wg-easy but are more dangerous because you are exposing things to the entire internet. with the wg-easy vpn, only you can see those ip addresses; with cloudflare tunnels, the entire earth can see your ips. use with caution!

start by installing the cloudflared app.
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/059eeaed-b200-4adc-a1c4-f35c88a9d656)

you only need to change one thing on the install, which is to copy & paste your tunnel token.

to build a tunnel on cloudflare follow these screens:

1. login to cloudflare and click the **Zero Trust** link in the left panel
2. now go to the left panel again, click **Access** > **Tunnels** > **+ Create a Tunnel**
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/c2d40d1d-a55d-4d62-89be-0f395ba966cf)
3. give it a name then click the blue button for **Docker**. the tunnel token is everything after the --token line and needs to be copied to the truenas install screen
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/df1b41ef-865e-4dff-92ac-0c32a119187e)

once thats done, go back to the **Tunnel** link in the left panel, click the 3 dots next to the tunnel we just made, then click **Configure**.
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/b852e217-1498-46b7-b968-fee15ba6952c)

now we want to add a public hostname
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/e4671bc6-b8cb-4e12-9ded-ad732867b609)

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/da1e275c-e3fe-4f66-a0e4-106d6cb1677c)
this is an example for reaching the wireguard interface, but you can add anything here. for the url field, i have used the container name, but you could just as easily use 192.168.1.215:51821 which is my truenas ip and port of the app i want to expose. if you want to use the container name instead of the server ip, go [here](https://truecharts.org/manual/SCALE/guides/linking-apps/) and scroll to the bottom of the page and watch the video.

## wg-easy

wg-easy is the best way to vpn back into your network. start by finding the app in the catalog:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/522ac8ad-67a4-48b4-b5c5-5c5a08e7e990)

you will need to change some settings upon install. 

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/1c4a0e69-4536-414d-889e-97104e0dd6d8)
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/1d8c0da0-3046-4039-a82f-f353c37ae0ac)

1. hostname or ip: your static ip or a domain name you own which points to your home ip

2. password for webui: change this

3. allowed ip entry: by default there is nothing added yet. this represents a value of 0.0.0.0/0 which = all ips which is a _full tunnel_. a full tunnel means when you connect to wireguard all of your traffic, no matter where it is going, will be routed through your truenas server first, then go out to the greater internet. i dont use this, i have a full vpn to do that. instead, i do a _split tunnel_. a split tunnel means only part of the traffic is routed through wireguard; the rest skips it and goes out to the web as if the vpn wasnt connected. to do this, we need to tell wg-easy which ip addresses we want to go through the tunnel. since my home network is a 192.168.1.x net, my entry for this line is **192.168.1.0/24, 10.8.0.0/24**. this tells wg-easy if i type in a 192.168.1.x address, or try to connect to another pc on the wg-easy vpn (which are the 10.8.0.x addresses) to route those through the vpn. everything else skips the vpn and just exits to the internet.

4. WG-Easy Environment: add these two lines. (format is name = value) 

WG_POST_UP = iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o br0 -j MASQUERADE; iptables -A INPUT -p udp -m udp --dport 51820 -j ACCEPT; iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT;

you need to do something before you add the command above. you will see the "br0" entry here a few times. this is the name of my network interface. yours is found in the **Network** tab in the **Interfaces** box, and should look something like enp3s0 or something similar. replace all of my "br0" with whatever your "enp5s0" is.

WG_PRE_UP = iptables -t nat -F; iptables -F;

5. Networking: change the top number to 51820 and the bottom number to 51821. this is standard for wireguard and will make your life 1000% easier for troubleshooting down the road. this means 51820 will be your port forward from your router and http://{truenasip}:51821 will be the address you use to add clients. 

once this is done, go to your **System Settings** > **Advanced** > **Sysctl** box and add these two items: (format is variable = value)

* net.ipv4.ip_forward = 1
* net.ipv4.conf.all.src_valid_mark = 1

last step, traffic will go from wherever you are to the ip/domain you added during install. the issue is your router will block this once it gets there. you need to set up a **port forward** from your router to your truenas ip in its settings. since your router is different than mine i cant help you here, but google how to do port forwarding for your router model and you'll find a youtube video on how to do it.

all done! now go to your truenas ip:51821, enter that password you changed, and start adding clients!


# Mullvad VPN

i wont get into the "which is the best VPN provider" argument here. i like mullvad bc its super anonymous, allows multiple forms of payment, and is the only one who didnt ask me to sign up for years at a time and pay upfront. i paid 5 euros once to try it for a month, and it stays at that rate no matter what. thats what sold me.

to use mullvad, sign up and click **Wireguard Configuration** from the left side panel.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/0ffbc5b5-61cf-4e2c-be38-d896df079d08)

click **Generate a WireGuard Key** in step 2, then select switzerland and a pick server. once that is selected, click **Download File**.


![image](https://user-images.githubusercontent.com/109609649/179789705-ef8437f9-e7ad-4ba1-bacc-93c89fad5315.png)
this key doesnt exist anymore so dont even think about it

follow the truecharts guide to modify the file:

[video](https://www.youtube.com/watch?v=zSNApt-Ojng)

or just remove the IPv6 and DNS entries like I did below:
![image](https://github.com/imjustleaving/trueNAS/assets/109609649/79049916-53ca-4f77-b376-f84e99297d5c)


youll notice when they save the vpn .conf file, they save it on a /mnt/ directory in the truenas server. this must be done like this; you cannot save the conf file to another computer, even though thats where u just downloaded it to from the mullvad website. to move the file to truenas, i suggest adding a dataset called vpn and sharing it so it can be accessed on your local machine.

![image](https://user-images.githubusercontent.com/109609649/179789751-19a26567-03c3-4f87-8800-38abc4b34285.png)
new dataset vpn at the bottom for our .conf file

to enable sharing, follow the steps from the [truenas scale documentation](https://www.truenas.com/docs/scale/scaleuireference/shares/) or watch this video ([windows](https://www.truenas.com/docs/files/scaleangelfishsmbshare.mp4) | [linux](https://www.truenas.com/docs/files/scaleangelfishnfsshare.mp4)) to show you how.

now u can see a folder on your local pc to access the vpn folder on your server so u can copy the .conf file to your truenas.

once all this is done, we need to configure our qbit to access the new wireguard network. edit your qbit Advanced settings to look like this:

![image](https://user-images.githubusercontent.com/109609649/179789820-af45b51c-f15d-4e10-a2d2-8acd2cd85770.png)

now using the wireguard wg0 network (sometimes its listed as "vpn") interface only on IPv4 addresses.

# Recyclarr

i've already shown some trash guides stuff with sonarr and radarr, but i will tell you the people behind trash guides take this stuff seriously. what i have shown is barely scratching the surface. this last (optional) piece is installing recyclarr to keep all the changes in trash guides synced to your radarr/sonarr. 

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/a52b3698-80d2-4422-bb6d-4de94c2e460d)
lets start by finding the app in truecharts.

installing recyclarr is super simple because we arent going to change any of the stock options. just scroll to the bottom and click **Save**.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/12a6c13b-8c71-44da-b3fc-263091835a7e)

once its running, click the 3 dots and then click **Shell**. once in the shell, run this command:
`recyclarr create-config`

this creates a config file, which we must now edit. enter the following command:
`vi /config/recyclarr.yml`

this will bring you into the vi text editor. its a huge pain because to do things like edit, save, and quit, the commands are not intuitive. heres a quick cheat-sheet:

Switching to insert mode (for inserting and editing text):

Press i to enter insert mode.

Saving and quitting:

Press Esc to exit insert mode, and then type :wq to save and quit the file.

Quitting without saving:

Press Esc to exit insert mode, and then type :q! to quit without saving.

Navigating within the file:

Move the cursor left: h

Move the cursor right: l

Move the cursor up: k

Move the cursor down: j


Copying and pasting:

Copy the current line: yy

Paste the copied line: p

What we want to do is attach our sonarr and radarr to recyclarr for syncing. to do this, locate the lines that start with **# Configuration specific to Sonarr** and **# Configuration specific to Radarr.** here we want to edit the lines just below that which say **base_url** and **api_key**. the base_url is the ip:port of our instance (for example 192.168.1.215:7878 for radarr) and you already know all about api keys at this point. copy and paste!

we also need to populate our recyclarr.yml config file with options for radarr and sonarr. to do this, type 

`recyclarr list release-profiles`

if you are using sonarr v3 and:

`recyclarr list custom-formats sonarr`

if you are using sonarr v4. 

copy and paste the list it gives you into the config file under the **trash_ids** list already present. overwrite what is there with the output you just got from the shell.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/3e08561f-c805-47a5-add8-b0996c22c6aa)

radarr is done the same way. type:

`recyclarr list custom-formats radarr`

to get the list of custom formats for radarr and copy and paste them into the config file.

once we have the urls and api keys in place, save and exit. there is stuff you can uncomment here, but i will show you how to do most of this in the webgui which makes things a little more simple.

now we want to run two commands:

`recyclarr sync radarr`

`recyclarr sync sonarr`

after this, lets go to sonarr as an example. our **Settings** > **Profiles** page looks a little different now:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/eccfc65b-41ef-405d-b1bb-04c48e033963)

All of these new items were just added by recyclarr and will be kept current as things change to make sure you only get the best files.

Radarr is a little different (soon sonarr will follow radarr's example).

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/bf34df00-c605-4816-a1e0-fe6ec7af9f6d)

Our **Settings** > **Custom Formats** page is _very_ busy! These are all from trash guides and need to be organized into a profile to make them work.

The best practice is to make 2 profiles: one for 1080p content and another for 4k.

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/a02b0c69-ca99-4eca-bc56-69df961b4947)

This is what my 1080p profile looks like:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/7f10baf9-c0ea-411b-8571-1e2f4089b5db)

I dont need all of the custom formats which trash guides gives me. i only need a little over a dozen to ensure i only get top quality stuff. the guide for how to do that is [here](https://trash-guides.info/Radarr/radarr-setup-quality-profiles/), which will also tell you what scores to put in. this page can get confusing, so go slow and READ. as a starting point, i use the [HD Bluray + Web](https://trash-guides.info/Radarr/radarr-setup-quality-profiles/#hd-bluray-web) for my 1080p profile. The expandable boxes tell me which custom formats to use and what their scores should be:

![image](https://github.com/imjustleaving/trueNAS/assets/109609649/7a318b41-e06d-43b5-a984-7b2e5641c242)

my 4k profile is based on the [UHD Bluray + Web](https://trash-guides.info/Radarr/radarr-setup-quality-profiles/#uhd-bluray-web). 

once you have inputted the scores for the custom formats trash guides tells you to, you are done. from now on, if something changes, recyclarr will auto-sync the custom formats nightly and you wont have to change anything in your sonarr/radarr instances. 


# All Done!

there are tons of more cool things u can do with this software suite. feel free to peruse the trash guides and other resources to tap the full potential of the arr suite.