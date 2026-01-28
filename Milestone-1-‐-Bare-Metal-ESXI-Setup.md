

# IP Assignments 

| Host    | IPMI           | Host (ESXi)     | xubuntu-wan (MGMT) | vcenter-350x | dc1        |
|---------|----------------|-----------------|--------------------|--------------|------------|
| super13 | 192.168.3.163  | 192.168.3.213   | 10.0.17.100       | 10.0.17.3   | 10.0.17.4 |


| fw-eth0       | fw-eth1    | fw-bluex (eth0) 480-WAN | fw-bluex (eth1) BLUEX-LAN |
|---------------|------------|-------------------------|---------------------------|
| 192.168.3.23  | 10.0.17.2  | 10.0.17.200            | 10.0.5.2                  |

# Hypervisor Setup

Using Rufus, upload an ISO to a USB stick and plug it into the spot on the server rack that correlates with your host. Mine was super13. Install ESXi and access the server via IP address. Mine being https://192.168.3.213 


Create a new datastore and select the open drive:

<img width="839" height="143" alt="image" src="https://github.com/user-attachments/assets/2395742a-e7f6-45e4-a615-b026569ec2ec" />

Create a new virtual switch and make sure to hit the x to remove the uplink:

<img width="842" height="214" alt="image" src="https://github.com/user-attachments/assets/f4f130a4-c1da-49e6-9e1c-74ba9f5016b9" />

<img width="717" height="310" alt="image" src="https://github.com/user-attachments/assets/c52ae5b3-a584-472b-8f3a-1d163c33beac" />

Create a new port group and connect to the previously created virtual switch:

<img width="640" height="406" alt="image" src="https://github.com/user-attachments/assets/2cf9a864-386c-4acf-9beb-b8745ba966a7" />

<img width="841" height="150" alt="image" src="https://github.com/user-attachments/assets/43ecbd2a-ee99-40ec-9a6b-af87172e576b" />


Create a MGMT VM:




Create FW VM:











