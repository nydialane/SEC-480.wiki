

# IP Assignments 

| Host    | IPMI           | Host (ESXi)     | xubuntu-wan (MGMT) | vcenter-350x | dc1        |
|---------|----------------|-----------------|--------------------|--------------|------------|
| super13 | 192.168.3.163  | 192.168.3.213   | 10.0.17.100       | 10.0.17.3   | 10.0.17.4 |


| fw-eth0       | fw-eth1    | fw-bluex (eth0) 480-WAN | fw-bluex (eth1) BLUEX-LAN |
|---------------|------------|-------------------------|---------------------------|
| 192.168.3.23  | 10.0.17.2  | 10.0.17.200            | 10.0.5.2                  |

# Hypervisor Setup

Using Rufus, upload an ISO to a USB stick and plug it into the spot on the server rack that correlates with your host. Mine was super13. Install ESXi and access the server via IP address. Mine being https://192.168.3.213 


## Create a new datastore and select the open drive:

<img width="839" height="143" alt="image" src="https://github.com/user-attachments/assets/2395742a-e7f6-45e4-a615-b026569ec2ec" />

## Create a new virtual switch and make sure to hit the x to remove the uplink:

<img width="842" height="214" alt="image" src="https://github.com/user-attachments/assets/f4f130a4-c1da-49e6-9e1c-74ba9f5016b9" />

<img width="717" height="310" alt="image" src="https://github.com/user-attachments/assets/c52ae5b3-a584-472b-8f3a-1d163c33beac" />

## Create a new port group and connect to the previously created virtual switch:

<img width="640" height="406" alt="image" src="https://github.com/user-attachments/assets/2cf9a864-386c-4acf-9beb-b8745ba966a7" />

<img width="841" height="150" alt="image" src="https://github.com/user-attachments/assets/43ecbd2a-ee99-40ec-9a6b-af87172e576b" />

## Upload the ISOs:

<img width="832" height="531" alt="image" src="https://github.com/user-attachments/assets/545a6811-b6f4-44d7-b80c-e4bf9f46457d" />

<img width="846" height="477" alt="image" src="https://github.com/user-attachments/assets/999ad0c4-fd3b-48c8-b7b6-382aaf3f3c80" />

## Create a MGMT VM:

<img width="837" height="525" alt="image" src="https://github.com/user-attachments/assets/81fcced1-69e4-4ef7-9cf3-1bb121f881e8" />

<img width="838" height="534" alt="image" src="https://github.com/user-attachments/assets/7933e53d-1609-43d5-b4a9-62ba8916c2ec" />

<img width="840" height="521" alt="image" src="https://github.com/user-attachments/assets/ccb2a385-f013-436a-986b-0a8d9630c571" />

## Create FW VM:

<img width="836" height="530" alt="image" src="https://github.com/user-attachments/assets/163282a0-4061-449c-b316-f9863c5c2b1f" />

<img width="776" height="300" alt="image" src="https://github.com/user-attachments/assets/02a5c854-897b-47e5-ad08-940dd86d6060" />

<img width="842" height="381" alt="image" src="https://github.com/user-attachments/assets/4e2f5a04-3821-4f1b-ab2d-b46628e594b4" />

<img width="829" height="530" alt="image" src="https://github.com/user-attachments/assets/2d263dff-734d-4d28-a73f-689648fe1103" />

<img width="840" height="222" alt="image" src="https://github.com/user-attachments/assets/a473b837-5011-4a60-ac8c-38cc9d2a5ea4" />

### On fw:

`show interfaces`

`delete interfaces ethernet eth0 hw-id`

`delete interfaces ethernet eth1 hw-id`

`commit`

`save`

`set interfaces ethernet eth0 address dhcp`

`set service ssh listen-address 0.0.0.0`

`commit`

`save`

`exit`

`poweroff`

### Once off, set the CD/DVD drive to Host Device 

<img width="710" height="509" alt="image" src="https://github.com/user-attachments/assets/7defde13-274d-4938-853b-e5dff3d80a25" />


### Take a snapshot

<img width="571" height="386" alt="image" src="https://github.com/user-attachments/assets/2523a7bb-b141-4546-b125-32bb64e643f2" />

`show interfaces`

`configure`

`delete interfaces ethernet eth0 address dhcp`

`set interfaces ethernet eth0 address 192.168.3.23/24 [fw-eth0 IP]`

`commit`

`save`

`ping 192.168.3.250 [default gateway for the Freeman lab]`

`set protocols static route 0.0.0.0/0 next-hop 192.168.3.250`

`set interfaces ethernet eth0 description CYBERLAB`

`set interfaces ethernet eth1 description 480-WAN`

`set interfaces ethernet eth1 address 10.0.17.2/24 [fw-eth1 IP]`
`set system name-server 192.168.4.4`

`set system name-server 192.168.4.5`

`set service dns forwarding listen-address 10.0.17.2`

`set service dns forwarding allow-from 10.0.17.0/24`

`set service dns forwarding system`

`set nat source rule 10 source address 10.0.17.0/24`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 translation address masquerade`

`set system host-name 480-fw-nydia`

`commit`

`save`

## On MGMT: 

<img width="831" height="566" alt="image" src="https://github.com/user-attachments/assets/394ecb85-9fb3-4437-8027-55a78bb2c4cb" />


<img width="868" height="600" alt="image" src="https://github.com/user-attachments/assets/2bf78eef-d0f0-4ca7-837e-b0d671ab8e2e" />

`sudo -i`

`wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh`

`chmod +x ubuntu-desktop.sh`

`./ubuntu-desktop.sh`


* Make sure the box's network adapter is on VM network or this will not work

<img width="846" height="667" alt="image" src="https://github.com/user-attachments/assets/f4598cb5-2338-451d-a698-e8c465574a70" />

### Once off, set the CD/DVD drive to Host Device 

<img width="842" height="674" alt="image" src="https://github.com/user-attachments/assets/d7571be7-f78f-46ff-bea3-ee187c182f92" />

### Set network adapter to 480-internal

<img width="837" height="663" alt="image" src="https://github.com/user-attachments/assets/bc4da247-a9a0-4e38-9b5b-6cf5775f472f" />

### create a privileged user

<img width="718" height="505" alt="image" src="https://github.com/user-attachments/assets/b8770be2-d216-4cb4-8b25-e85ac1dc985b" />

# Deliverables

* from xubuntu-wan tracepath to champlain.edu with 4 hops, print out the IP address as well (see switches in video)

`tracepath -bm 4 champlain.edu`

* Named xubuntu-wan administrative user

`sudo echo ok`

and/or

'id'

should show sudo

* Your IP is 10.0.17.100

`ip a`

* browse to or curl champlain.edu

