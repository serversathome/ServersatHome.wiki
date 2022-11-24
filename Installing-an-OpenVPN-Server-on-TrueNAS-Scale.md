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