
## Install PowerCLI and Ansible dependencies

[GreenMountainCyber-1](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/)

Ansible:

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
<img width="890" height="167" alt="image" src="https://github.com/user-attachments/assets/b80f3490-e2a2-43eb-874c-5ffbc62cbe0a" />

```
cat >> ~/.ansible.cfg << EOF                                                             
[defaults]
host_key_checking = false
EOF
```

### PowerCLI:

logout an in if you've just installed snapd, so that is added to path for current user


* Powershell Snap

```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```

<img width="923" height="67" alt="image" src="https://github.com/user-attachments/assets/86578640-22a5-4b4c-8c7d-f700c1436552" />


* PowerCLI Libraries
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

***

[GreenMountainCyber-2](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots)

Creating a full clone VM from a linked clone -

# Powercli to clone DC1 to make a server2019 base VM

### Connect

`$vcenter="vcenter.range.local"`

`Connect-VIServer -server $vcenter`

<img width="422" height="65" alt="image" src="https://github.com/user-attachments/assets/f3e7d62d-ef23-4abb-8aa4-3101ea85da63" />

Base code:
```
### Source VM

# Stores property of VM into the variable
`$vm=Get-VM -Name server.2019.base`

# Pulls snapshot from the name of the snapshot
`$snapshot = Get-Snapshot -VM $vm -Name "Base"`

# is going to store the actual ESXi host properties
`$vmhost = Get-VMHost -Name "esxi1.range.local"`

# ds = datastore, look for the name specifically a folder name
`$ds=Get-DataStore -Name BASEVM`

# sets up a string that says .link and appends the vm, modular way to name a vm
`$linkedname = "{0}.linked" -f $vm.name`

### Create the temporary VM

# all variables set up in the commands above

`$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

### Create the Full VM
`$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

### A new Snap Shot
`$newvm | new-snapshot -Name "Base"`

### Cleanup the temporary linked clone
`$linkedvm | Remove-VM`

```


What I did:

```
Get-VM

# set variable for vms 

# for AD
$vmAD = Get-VM -Name 480-AD-Nydia

# for FW
$vmFW = Get-VM -Name 480-FW-Nydia

# for MGMT
$vmMGMT = Get-VM -Name 480-MGMT-Nydia
```


* pull snapshots
```
# for AD
$snapshotAD = Get-Snapshot -VM $vmAD -Name "2/4"

# for FW
$snapshotFW = Get-Snapshot -VM $vmFW -Name "2/4"


# for MGMT
$snapshotMGMT = Get-Snapshot -VM $vmMGMT -Name "2/4"
```

*  get some additional variables named

```
$vmhost = Get-VMHost -Name "192.168.3.213"
Get-Datastore

# note which one (if more than one option) has the most space - for me it was datastore2
$ds = Get-Datastore -Name "datastore2"
```

* temporary linked VMs


```
### SET LINKED NAMES

# for AD
$linkednameAD = "{0}.linked" -f $vmAD.name

# for FW
$linkednameFW = "{0}.linked" -f $vmFW.name

# for MGMT 
$linkednameMGMT = "{0}.linked" -f $vmMGMT.name

### CREATE LINKED CLONE

# for AD
$linkedvmAD = New-VM -LinkedClone -Name $linkednameAD -VM $vmAD -ReferenceSnapshot $snapshotAD -VMHost $vmhost -Datastore $ds

# for FW
$linkedvmFW = New-VM -LinkedClone -Name $linkednameFW -VM $vmFW -ReferenceSnapshot $snapshotFW -VMHost $vmhost -Datastore $ds

# for MGMT
$linkedvmMGMT = New-VM -LinkedClone -Name $linkednameMGMT -VM $vmMGMT -ReferenceSnapshot $snapshotMGMT -VMHost $vmhost -Datastore $ds
```

* create full VM

```
# for AD
$newvmAD = New-VM -Name "server.2019.gui" -VM $linkedvmAD -VMHost $vmhost -Datastore $ds
# for FW
$newvmFW = New-VM -Name "vyos.base" -VM $linkedvmFW -VMHost $vmhost -Datastore $ds
# for MGMT
$newvmMGMT = New-VM -Name "xubuntu.vase" -VM $linkedvmMGMT -VMHost $vmhost -Datastore $ds
```
Check out VMs...nice

<img width="397" height="209" alt="image" src="https://github.com/user-attachments/assets/d6a00db9-57c6-4454-8a95-528a9f614113" />

* Get snapshots of the new VMs
```
# for AD
$newvmAD | new-snapshot -Name "base"

# for FW
$newvmFW | new-snapshot -Name "base"

# for MGMT
$newvmMGMT | new-snapshot -Name "base"
```
* delete temporary VMs
```
# for AD
$linkedvmAD | Remove-VM

# for FW
$linkedvmFW | Remove-VM

# for MGMT
$linkedvmMGMT | Remove-VM
```
Check out VMs...bye bye

<img width="406" height="166" alt="image" src="https://github.com/user-attachments/assets/d1320b13-9df4-462e-8e33-9fbb2c7a4a06" />

Correcting my name typos
```
Get-VM -Name "server.2019.gui" | Set-VM -Name "server.2019.gui.base"

Get-VM -Name "xubuntu.vase" | Set-VM -Name "xubuntu.base"
```

Checking out VMs ... better

<img width="404" height="154" alt="image" src="https://github.com/user-attachments/assets/12389254-5416-4632-aff8-2e7669332f7c" />

## On VCenter:

Add two new folders, PROD and BASE VMs

<img width="803" height="378" alt="image" src="https://github.com/user-attachments/assets/f10ca3c3-186f-42be-9190-6fb271d09a25" />

Move the base VMs to the folders and the others to PROD


[GreenMountainCyber-3](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/)

# Ubuntu Server Configuration

* Upload ISO from X drive

<img width="824" height="710" alt="image" src="https://github.com/user-attachments/assets/462c892d-4c8f-4467-8fe1-da8ca3a24829" />

<img width="939" height="463" alt="image" src="https://github.com/user-attachments/assets/4863ee53-29cc-4455-94d3-b00f80f5415d" />

<img width="699" height="508" alt="image" src="https://github.com/user-attachments/assets/c66a9b05-c8da-4b27-94c0-48df03c14fa8" />

<img width="656" height="319" alt="image" src="https://github.com/user-attachments/assets/2aa10005-4e89-45f8-b0fc-012887b85c78" />

* Click through defaults until this screen and fill it out

<img width="1041" height="315" alt="image" src="https://github.com/user-attachments/assets/36eef271-3244-4c61-9496-8da18333a8da" />

<img width="810" height="265" alt="image" src="https://github.com/user-attachments/assets/79774f48-d0df-4988-a054-5f3d674e8886" />

* Switch to Host Device 

<img width="648" height="44" alt="image" src="https://github.com/user-attachments/assets/7ce4ebc3-a804-4787-9899-c6a140e69b9c" />

* Do commands to disable ipv6
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```



* Fix netplan 

`cd /etc/netplan`

find the config file

`ls`

`sudo vi 00-installer-config.yaml`

* remove the lines-

<img width="549" height="232" alt="image" src="https://github.com/user-attachments/assets/517710bf-c0d8-46d3-b918-64bd71a1e5bd" />

`sudo netplan apply`

shut it downnnnnnn

`shutdown -h now`

## FIX DHCP:

Finish install ?? for some reason

Set all devices to automatic assignment

Add the default gateway for some reason via AD interface

<img width="954" height="355" alt="image" src="https://github.com/user-attachments/assets/4b8fef3d-279f-4e1f-b3c2-306a31a10060" />


# Deliverables:

* Show base VMs on vSphere

* Show that they get an address via DHCP


* Do a sample run of the new ubuntu server 

```
$vcenter="vcenter.range.local"
Connect-VIServer -server $vcenter
$vmUS = Get-VM -Name “Ubuntu Server”
$snapshotUS = Get-Snapshot -VM $vmUS -Name "2/4"
$vmhost = Get-VMHost -Name "192.168.3.213"
$linkednameUS = "{0}.linked" -f $vmUS.name
$ds = Get-Datastore -Name "datastore2"
$linkedvmUS = New-VM -LinkedClone -Name $linkednameUS -VM $vmUS -ReferenceSnapshot $snapshotUS -VMHost $vmhost -Datastore $ds
```
* Walkthrough of documentation