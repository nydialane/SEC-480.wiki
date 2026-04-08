# 7.1 Create a Rocky 9.1 Base VM

* the amazing seraphim gerber has created a tutorial for renewing the vcenter license


[here](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/wiki/Extending-ESXi-Host-Trial-License)


* upload a new ISO to datastore2 - [minimal ISO](https://rockylinux.org/download)

<img width="551" height="505" alt="image" src="https://github.com/user-attachments/assets/c48e2e4f-509a-4a99-800a-bc566a62f164" />

* install the ISO!

* create root password then install

<img width="1073" height="783" alt="image" src="https://github.com/user-attachments/assets/b5e6a4de-aad2-4e5d-bde5-e8a916b1c8c5" />

* set to 480 network  and give a static IP address

<img width="585" height="255" alt="image" src="https://github.com/user-attachments/assets/2935a33c-803d-4c0c-a0f1-6a61935bd707" />

* use wget to get this [file](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) and chmod then run it

```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
chmod +x rhel-sealer.sh
./rhel-sealer.sh
```

* set it back to automatic 



# 7.2 DHCP on fw-blue1 and a static (or dynamic) route on 480-fw


* a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface

* I had already done this previously but if it wasn't then you'd run this on 480-fw:

```
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
```

* Using an ansible playbook, create the DHCP pool on fw-blue1

* firstly make a inventory file for fwblue

[inventory file](https://github.com/nydialane/SEC-480/blob/main/ansible/inventories/blue13-fw-vars.yml)

* dhcp playbook for 50-100 pool

[dhcp playbook](https://github.com/nydialane/SEC-480/blob/main/ansible/dhcp-blue13.yaml)

* install ansible

```
sudo apt install ansible
```

* run the playbook

```
ansible-playbook -i blue13-fw-vars.yml dhcp-blue13.yaml
```

* ran into some errors

<img width="1079" height="240" alt="image" src="https://github.com/user-attachments/assets/da12a3d8-a75b-43db-976c-87ed63608930" />

* install pip

```
sudo apt install python3-pip
```

* I had to run as non sudo and ssh to create a known connection

* NOW make 3 rocky linux linked clones using 480 utils

<img width="1430" height="872" alt="image" src="https://github.com/user-attachments/assets/385394c0-a362-4724-bb11-90963ee1e5e2" />

* turn them on - check that they got a DHCP IP

<img width="688" height="1064" alt="image" src="https://github.com/user-attachments/assets/132ee05f-46d0-4fe4-8667-b2fa05de49d4" />


# 7.3 Post Provisioning Rocky-1-3 with Ansible

Your ansible playbook should do the following:

* add a public key for the deployer user

* create a sudoers drop-in file for no password elevation to root by deployer

* change the hostname

* change the dhcp ip address to static (10.0.5.10,11,12)

***

* create new rocky.yml

[rocky yml file](url)
