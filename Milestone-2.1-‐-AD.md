# Installing Win Server 2019:

## Create new VM - 

* 2cpu 
* 4gb RAM 
* 90gb HDD 
* Network adapter on VMNet for now
* SELECT THIN PROVISION
* Don’t enable Windows based virtualization security

<img width="702" height="447" alt="image" src="https://github.com/user-attachments/assets/0eaa00c2-7487-4a95-9731-b2554e0323d2" />

<img width="699" height="440" alt="image" src="https://github.com/user-attachments/assets/7abcc358-3bcd-4e39-91cb-085ff8b14a91" />

<img width="704" height="483" alt="image" src="https://github.com/user-attachments/assets/1cab9107-088a-44c3-b195-bf80d4b1b279" />

* Standard - Desktop Experience

<img width="698" height="519" alt="image" src="https://github.com/user-attachments/assets/046b8837-1d85-47ca-99e1-13c6d7d83fd9" />

* Click custom and install

<img width="699" height="519" alt="image" src="https://github.com/user-attachments/assets/22f8c988-e0de-497a-a991-45364c4345d3" />

* Do CTRL+SHIFT+F3 to enter audit mode once this screen appears

<img width="702" height="517" alt="image" src="https://github.com/user-attachments/assets/5f2d4471-1720-420d-8811-5be2b87e1965" />

* Close this pop up (x)
<img width="701" height="458" alt="image" src="https://github.com/user-attachments/assets/1029a260-89bb-44fb-afc4-c5d60e1b260a" />

* Enter sconfig:

* Set updates to manual

<img width="580" height="87" alt="image" src="https://github.com/user-attachments/assets/867dd123-fa41-4b0e-a3c8-b2bd03880d7e" />

* Change timezone

<img width="359" height="22" alt="image" src="https://github.com/user-attachments/assets/bac84428-c313-444c-b15a-09bc52c63d87" />

<img width="601" height="665" alt="image" src="https://github.com/user-attachments/assets/24332680-567b-438b-9ea6-21fc4bd7e16b" />

* Install all (a) updates

<img width="698" height="179" alt="image" src="https://github.com/user-attachments/assets/4132c56e-8629-4f87-b68f-98222a556fdc" />

### Install VMware Tools

<img width="702" height="420" alt="image" src="https://github.com/user-attachments/assets/dd782fbc-2c26-4558-9133-51589f470434" />

* Boot in the OS

<img width="696" height="450" alt="image" src="https://github.com/user-attachments/assets/aa6739ee-4d65-42bc-973c-c7e9a2a58863" />

* Choose Typical

<img width="552" height="437" alt="image" src="https://github.com/user-attachments/assets/cf44184d-a569-4f37-b075-8033047fd61b" />

* Use wget to get the file and save to file for us to copy and paste from:

`wget “https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1” -Outfile .\windows-prep.ps1`

`Notepad windows-prep.ps1`

* Copy and run each line individually from the file. Uncomment commands

<img width="703" height="269" alt="image" src="https://github.com/user-attachments/assets/f5cff0f4-abab-4f3d-9089-d82c8b3a5bf8" />

* Make sure AD does not have a MAC address. Delete the network adapter if it does and create a new one. 


<img width="701" height="469" alt="image" src="https://github.com/user-attachments/assets/59e853ba-b9b5-43ac-acdf-49bb8de7fd64" />

* Switch CD/DVD drive to host device:

<img width="619" height="44" alt="image" src="https://github.com/user-attachments/assets/b57c6a72-19cd-4101-b24b-55734436d6ff" />

* Take a snapshot of the AD VM:

<img width="531" height="167" alt="image" src="https://github.com/user-attachments/assets/44d51264-a83f-4af9-b082-4edef6ae83c0" />

* Rename the host:

<img width="699" height="635" alt="image" src="https://github.com/user-attachments/assets/e6153f8e-650b-4a14-8580-3f44649f634c" />

## Install adds 
I used this [tutorial](https://medium.com/@serkanturan_79203/installing-active-directory-with-powershell-ea48de56088c ) 

`Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`

`Import-Module ADDSDeployment`

`Install-ADDSForest -DomainName "YourDomainName.com" -InstallDNS`

`Import-Module ADDSDeployment`

`Install-ADDSForest -DomainName "nydia.local" -InstallDNS`

`#check installation status`

`Get-Service adws,kdc,netlogon,dns`

### Create domain admin user:

* Make a password -

`$password = ConvertTo-SecureString "YourStrongPassword" -AsPlainText -Force`

* Create the user -

`New-ADUser -SamAccountName "firstname-adm" -UserPrincipalName "firstname-adm@firstname.local" -Name "firstname-adm" -Enabled $true -AccountPassword $password -ChangePasswordAtLogon $false`

*  Add the user to the domain admins group - 

`Add-ADGroupMember -Identity "Domain Admins" -Members "firstname-adm"`

* Create a DNS zone and forwarder:

`Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest" -DynamicUpdate "Secure"`

`Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru`

* Create A records for all but dc:

`Add-DnsServerResourceRecordA -Name "HostnameOfDevice" -ZoneName "firstname.local" -IPv4Address "IP.Address.Of.Device"`

<img width="701" height="46" alt="image" src="https://github.com/user-attachments/assets/ae2e301c-022d-4194-ac9b-6af813f33b63" />

* Create PTR records:

Add-DnsServerResourceRecordPtr -Name "<LastOctet>" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "hostname.firstname.local"

<img width="703" height="47" alt="image" src="https://github.com/user-attachments/assets/64eca99b-634c-406f-b7b2-29600bda261e" />

* Completed PTR records

<img width="700" height="126" alt="image" src="https://github.com/user-attachments/assets/47330100-0e08-4445-8415-56c8fb80c613" />

* Completed A records

<img width="703" height="264" alt="image" src="https://github.com/user-attachments/assets/d7806abd-3411-475e-a534-1e98e022abd9" />

## Enable Remote Desktop via powershell:

* On the SSH session into AD -

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

<img width="702" height="31" alt="image" src="https://github.com/user-attachments/assets/5aacc6ab-6809-4f25-8196-f151226db5ca" />

### Install RDP Client on MGMT (Remmina):

`Sudo apt update`

`Sudo apt upgrade`

`sudo apt-add-repository ppa:remmina-ppa-team/remmina-next`

`sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`

<img width="498" height="317" alt="image" src="https://github.com/user-attachments/assets/1a144ea3-dbab-4323-bd84-47af9221d541" />

* Create RDP connection for dc1:

<img width="701" height="438" alt="image" src="https://github.com/user-attachments/assets/5907afac-670d-43bb-9d58-232d33e6fa99" />

Save and connect -> accept certificate

<img width="701" height="571" alt="image" src="https://github.com/user-attachments/assets/934aa3cd-d1ec-4ce9-a46b-c8787e6519cd" />

### SSH from MGMT to Windows Server for DHCP Setup -

`# install dhcp`
`Install-WindowsFeature -Name DHCP -IncludeManagementTools`

`# check if working`

`Get-WindowsFeature -Name DHCP`


`# Create the DHCP Zone`

`Add-DhcpServerv4Scope -Name "dhcpscope1" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 | Set-DhcpServerv4OptionValue -DnsServer "10.0.17.4" -Router 10.0.17.2 -DnsDomain "nydia.local"`


`# Add the DHCP server to the DC`

`Add-DhcpServerInDC -DnsName firstname.local -IpAddress 10.0.17.2`

`# Restart DHCP`

`Restart-service dhcpserver`

* Check things worked 

<img width="704" height="398" alt="image" src="https://github.com/user-attachments/assets/993a252d-1d4b-4fdb-9321-1ed5d76815c5" />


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


