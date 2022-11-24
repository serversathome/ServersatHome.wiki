ive seen many youtube videos and walkthroughs on how to do this properly and none of them worked for me. not to say the people who made them were bad. just the opposite in fact - many of them provide the basis of instruction for this guide. but i wanted to do this as simply and quickly as possible, and this is what ive found (after many excruciating hours) was the best way not previously documented anywhere. 

also, many people want to be able to get to their routers, switches, and VMs on their home network when connecting through the VPN. this guide successfully accomplished that.

# A Note on Privacy

this guide was created on a virtual machine which was then destroyed. all settings, IPs, API keys, and the like no longer exist, and are therefore, unredacted for your convenience. i was never here, you never saw me.

# Bare Metal TrueNAS Scale

getting TrueNAS up and running is pretty easy and since you are trying to run a VPN server i will assume at least _some_ technical knowledge. as such, if you have a new install of TrueNAS Scale and want to get it up and running, i suggest you follow [this documentation](https://www.truenas.com/docs/scale/gettingstarted/install/) to do so.

# Certificates

since we're here to setup an openvpn server, why do i start with certs? simply put, the best way to do this is to setup the certs prior to the server because the server depends on the certs. doing it in this order will save magnitudes of time, trust me.

navigate to Credentials > Certificates on your turenas menu.

![image](https://user-images.githubusercontent.com/109609649/203800128-2dcea2de-acd0-48c5-92ff-9a5c9879a9a8.png)

we need to start by creating a **Certificate Authority**. follow me.

![image](https://user-images.githubusercontent.com/109609649/203800496-6f74a4c4-748a-49bb-ac37-ed9bfce5477e.png)

click this **Add** button and enter the information shown here.

![image](https://user-images.githubusercontent.com/109609649/203800696-903467a9-7700-4052-82ac-14a2075a81d6.png)

name it anything you want, but i go with this naming scheme because later it will make things easier to identify. be sure to choose the **Openvpn Root CA** from the **Profiles** combo box. 

click through until u get to step 3: **Certificate Subject**.

![image](https://user-images.githubusercontent.com/109609649/203801303-8b0c8efc-abe3-49ad-a677-3703d45092b6.png)

pay close attention here. none of what u fill in in any of the top boxes matters. however, _you have to remember it for later_! so either use the truth because its easiest to remember, or use nonsense that u write down because u will need to be able to reproduce it accurately later.

the parts that _do_ matter are the **Common Name** and the **Subject Alternative Names. Fill out both the same!**

a note here, i used a fully qualified domain name (FQDN) i got from cloudflare. u dont have to. if u want, you can type an actual IPv4 address in here. note however, if you are at home and have a dynamic IP which eventually changes, your VPN will break.

click through the rest and hit the blue Save button.