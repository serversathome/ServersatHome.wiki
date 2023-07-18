# This Feature Is Being Eliminated

update folks - as of the lastest update to truenas scale (22.12) openvpn is being deprecated and eliminated. i will leave this guide here, but beware, soon this wont be available anymore....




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

## Certificate Authorities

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

## Certificates

now lets add an openvpn server cert. 

![image](https://user-images.githubusercontent.com/109609649/203803159-a73f611e-ca9e-4f2a-bb65-891050ec1080.png)

![image](https://user-images.githubusercontent.com/109609649/203803361-3049ff5f-f350-4e70-8abc-46a4d3a03bdd.png)

again, name this whatever you want, but i go with this naming scheme for easy identification later. be sure to use the **Openvpn Server Certificate** option in the combo box!

![image](https://user-images.githubusercontent.com/109609649/203803670-ae31f5d7-6328-42cf-a0f9-33e028e72fa1.png)

in the **Signing Certificate Authority** box, you'll see the openvpn_CA we just created from the last step. select this.

![image](https://user-images.githubusercontent.com/109609649/203804068-d06e844d-9d30-48f0-8d7e-6699cbc29738.png)

in step 3: **Certificate Subject**, you see the same screen as before. **you must use the same values as u entered them from the cert authority!** mine are left blank here to make sure u read this instruction.

leave everything else default and click the blue **Save** button at the end.

![image](https://user-images.githubusercontent.com/109609649/203804726-92ee003d-b174-4264-8833-1e44a8e03987.png)

now your screen should look like this.

# Setting up the Server

now we get to the fun part. 

![image](https://user-images.githubusercontent.com/109609649/203805171-81e362bf-3dbc-4bc0-b123-60bfe2abd88e.png)

click **Network**, then navigate to the **OpenVPN** section, and click the word **STOPPED** on the line that says **Server**.

![image](https://user-images.githubusercontent.com/109609649/203805856-0c8a27d6-6933-48b1-b751-4f48dc48794e.png)

pay close attention here! select your server cert from the first combo box for **Server Certificate** and the openvpn_CA from the **Root CA**, which should be your only options. 

the box that says **Server** is asking you what network addresses should be used for connecting clients. this should be a private address range that is **NOT** the same as your home network. for example, if the router which your truenas server sits on gives out IPs on the 192.168.1.0/24 network, **you cannot use that here!** use any other private IPv4 that isnt that address range!

the **Authentication Algorithm** as well as the **Cipher** are just examples. use whatever u want. [note: when i used the RSA Algorithm shown here, windows didnt recognize it, so maybe dont use this one for your production server if u have windows endpoints]

i change the **Protocol** to TCP but thats up to you.

check the box for **TLS Crypt Auth Enabled**.

the **Additional Parameters** box is important. copy this into it:

`push "route 192.168.1.0 255.255.255.0"`

`push "redirect-gateway def1"`

**the IPv4 address range for the first line is important**. 192.168.1.0 is the range of addresses given out from the router which my truenas sits on. if yours is different, it needs to go here instead of what i typed. dont touch the second line.

click **Save** at the bottom. it will exit you to the **Network** screen. 

![image](https://user-images.githubusercontent.com/109609649/203807819-fae0ba31-4846-43ed-bb9e-c2dfc585c98b.png)

now click the **Play arrow** on the **OpenVPN Server** line. it should start and now say **RUNNING**.

## Pushing Traffic to the Network

now we need to add a static route to push traffic to the network as a whole. go to the **Network** > **Static Routes** box and click **Add**.

![image](https://user-images.githubusercontent.com/109609649/203841368-2960cbdd-b0be-44b4-929e-423bd7d3bf80.png)

![image](https://user-images.githubusercontent.com/109609649/203841543-f4f29503-8493-4425-9955-27b7d64494ff.png)

the **Destination** is the addresses we told openvpn to hand out earlier. make sure to add the "/24" at the end for the subnet.
the **Gateway** is the address of the truenas server on your network.

![image](https://user-images.githubusercontent.com/109609649/203841929-392692cb-c4ba-4767-b1ef-80c73d9b6bc2.png)

now it should look like this.

one more thing - we need to update the iptables. go to **System Settings** > **Advanced** > **Init/Shutdown Scripts**

![image](https://user-images.githubusercontent.com/109609649/203842064-8505d8df-c478-40e6-a24f-50ea474f5d18.png)

![image](https://user-images.githubusercontent.com/109609649/203842097-14ca8bbd-9273-4d48-9a38-6212d40afb32.png)

click the Add button and make your screen look like mine:

![image](https://user-images.githubusercontent.com/109609649/203842342-e353998a-4276-4642-99e0-72cb2bf745ef.png)

the line in the **Command** box is this:

`iptables -t nat -A POSTROUTING -s 10.1.1.0 -o ens3 -j MASQUERADE`

1. the things you have to change are the 10.1.1.0 to the addresses u assigned your openvpn server to hand out
2. the "enp3s0" which is the network adapter. to find out what _your_ network adapter is, click the Network tab and look right under where it says Interfaces and there should be two blue arrows (one up and the other down). the text to the right of that is the name of your ethernet adapter.

![image](https://user-images.githubusercontent.com/109609649/203842705-5a53bbb1-6aa2-4b38-a05d-7e7545754399.png)

after u click **Save** this is what is looks like. this script runs on reboot, so reboot your server now to initiate it. [if u dont want to reboot, copy and paste it into the shell and execute it from there]

# Adding Clients

clients are added with certificates. go back to the **Credentials** > **Certificates** page and click **Add** to add more. note here: each device needs its own cert. in other words, if i want to let john smith on my openvpn network and john has a laptop and a phone, he needs 2 certs: one for his laptop and one for his phone. 

![image](https://user-images.githubusercontent.com/109609649/203826717-679c6ade-f6e2-4777-a6e8-4e4833b00896.png)

to give john smith a cert so he can use our vpn, make the screen look like this, being sure to choose **Openvpn Client Certificate** in the **Profiles** box. click **Next**.

![image](https://user-images.githubusercontent.com/109609649/203827004-3bbbdcaf-b851-4a43-b0ea-bb91100672da.png)

now select our root CA from the **Signing Certificate Authority** box as shown below:

![image](https://user-images.githubusercontent.com/109609649/203827165-22a99b9a-d63a-4162-ae34-f7c138e39860.png)

remember this screen? you already know what to fill out. a note here, this is the pain in the butt part about openvpn - we have to do this for _every single device_ that wants to connect. its kind of tedious.

![image](https://user-images.githubusercontent.com/109609649/203827367-e35d4c53-8df7-4ec0-b1ba-c1980ad79454.png)

leave everything else set to the defaults and click **Save** at the end.

![image](https://user-images.githubusercontent.com/109609649/203827732-78cae685-c6f5-4924-8f47-a5fc5e906642.png)

now your **Certificates** section should show john_smith's new cert at the bottom.

now what? we have a cert for a client, but how do they use it?

go back to the **Network** tab and click the word **RUNNING** in the Open VPN section.

![image](https://user-images.githubusercontent.com/109609649/203828128-d6935d2e-db35-4e9a-8278-401fe50731fd.png)

click the **Download Client Config** button in the bottom right corner and find our new john_smith cert.

![image](https://user-images.githubusercontent.com/109609649/203828244-1805df81-21c5-4390-b39d-33d18d8f1304.png)

![image](https://user-images.githubusercontent.com/109609649/203828298-de5e55ea-bdca-4b5a-bb26-7c0f711b70be.png)

click Save and it will download it to your local computer. we're not done yet.

![image](https://user-images.githubusercontent.com/109609649/203828448-253de3d7-764a-4622-93ee-c55de141a865.png)

we're going to see a file that looks like this. we need to right-click it and open it with a text editor. this is what you are going to see:

![image](https://user-images.githubusercontent.com/109609649/203828561-9f565225-1d3a-45cc-84a7-d364a794fdf2.png)

the problem is on line 5. openvpn is broken in truenas scale. line 5 should be the FQDN we entered earlier. notice how it says "192.168.1.151" in the picture? thats the address of my truenas server on my network. this is the wrong value. we need to correct it and then save the file. to follow the example we have been using, enter the FQDN from the certs we typed here:

![image](https://user-images.githubusercontent.com/109609649/203829075-36219de0-8164-4b96-af64-71f8256607d0.png)

it looks like this after is been edited. save the file.

you can distribute this file anyway you want to, but be warned, this is like a key to your network - anyone that has it can get in. most people will just email this as an attachment. others will use USB drives. up to u. but u need to get this to whoever is going to be remoting into your network.

# Port Forwarding on the Router

before we can allow clients to connect, we have to open a port on our router. if you have no idea what im talking about, i will simplify it quickly. your router blocks traffic that doesnt originate from your network from getting through. since openvpn connections originate from _outside_ your home network, an exception has to be made to let those connections in. 

unfortunately, all routers are different, so there is no one size fits all guide to telling you how to do this. if you use Verizon FiOS, your menu should look something like this:

![image](https://user-images.githubusercontent.com/109609649/209973653-cdcff406-081c-4bdd-a50a-cac1b6cfe04b.png)

other routers look different, but the terminology should be the same. you want to add an entry in the port forwarding rules that looks like this:

![image](https://user-images.githubusercontent.com/109609649/209973792-59415451-b93b-4ee1-93ab-4167feb9d8d3.png)

this rule says that traffic coming into the router public ipv4 address to port 1194 needs to be forwarded to my truenas box on the same port, always. now clients outside my network can connect to my truenas openvpn server.

## From the Client Side

clients (most likely on windows machines) will need the **Openvpn Connect Client** fro openvpn.net

![image](https://user-images.githubusercontent.com/109609649/203830156-308ad472-49f6-4a3e-b584-76ef9942ccd5.png)

once downloaded and installed, the need to click File at the top and browse their local hard drive for where they saved it.

![image](https://user-images.githubusercontent.com/109609649/203830635-1e66c72b-84ea-445d-9b27-efd8829530fc.png)

after the file is selected the profile will look like this:

![image](https://user-images.githubusercontent.com/109609649/203840775-aaaa45d1-b52e-4d90-8083-72778fcb8f19.png)

and once its connected it will look like this:

![image](https://user-images.githubusercontent.com/109609649/203840400-3236b232-66a0-4870-82e8-c9669c64b7b7.png)

# The Easier Way

did this seem really hard? there is a much easier way, and that way is wg-easy. go to **Apps** > **Available Applications** then search for wg-easy.

![image](https://user-images.githubusercontent.com/109609649/203844304-c1b40d52-717b-45ed-a115-406ad92ca0de.png)

[if you havent added the Truecharts catalog you wont see this app. follow [these steps](https://old.truecharts.org/manual/Quick-Start%20Guides/01-Adding-TrueCharts/) to add the catalog then continue]

install the app, giving it whatever name you want. the only thing you have to change on the install is the **WG_HOST** and **ADMIN_PASSWORD** in step 3: **App Configuration**. everything else leave default and click Save.

![image](https://user-images.githubusercontent.com/109609649/203844684-845f91dd-4eed-45bb-915c-da4e817b020c.png)

open the app once its installed and youll be greeted by this page:

![image](https://user-images.githubusercontent.com/109609649/203844859-f0809a59-02aa-49f8-b75c-ebd6eb0c2e97.png)

use the admin password you entered during setup and youll be brought to the gui manager.

![image](https://user-images.githubusercontent.com/109609649/203844950-b5a8ed2b-f2b2-4172-a9ce-069b925a0bde.png)

click **+ New** to add clients and the buttons give you an option for a QR code or a downloadable key (just like openvpn except we dont have to edit anything). the sliders allow you to block a connection temporarily, or u can use the trash can to permanently revoke a cert.

your clients need the wireguard client installed, which they can download from wireguards website:

![image](https://user-images.githubusercontent.com/109609649/203845535-c266bd46-4700-4e95-ac1a-a09df9ac19e6.png)

just like openvpn, once they have the key you send them they click **Import tunnel(s) from file**, locate the key, and then click the **Activate** button to connect to the server.

![image](https://user-images.githubusercontent.com/109609649/203845645-eb2e8844-6021-4b8e-bedd-557d00a91736.png)

![image](https://user-images.githubusercontent.com/109609649/203845698-fc52017a-7719-47ff-a75a-e48de356866b.png)

**dont forget** that wireguard also requires port forwarding on the router. follow the steps above to add port forwarding on your router, except use port 51820 (unless you changed the default) for wireguard.

![image](https://user-images.githubusercontent.com/109609649/209974317-7111db09-5ab3-4ff8-9b41-98ab9c5a081e.png)

