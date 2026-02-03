Change the MGMT box to point the CD/DVD drive to the VMware-VCSA file in the Datastore ISO file

<img width="757" height="452" alt="image" src="https://github.com/user-attachments/assets/8aa6c55d-b33c-4dcc-9503-0ac219fb8720" />

MAKE SURE YOU HIT CONNECT

Change network settings for DNS servers and domain:

|
<img width="661" height="314" alt="image" src="https://github.com/user-attachments/assets/6995cd1b-b83c-492b-8775-2c7e0b4c15e4" />



``# go into the new``
``cd /media/nydia/VMware\ VCSA/``

``# get to the installer ``

``cd vsca-ui-installer/lin64``

``# run the installer``

``./installer --no-sandbox``


Click **Install**


Continue until the "Vcenter Server deployment target" screen

<img width="1019" height="815" alt="image" src="https://github.com/user-attachments/assets/45ea1968-2dd0-4242-bbe4-477b93e60c63" />

Accept the certificate 

Check that there is a proper connection by doing nslookup against the box

<img width="430" height="81" alt="image" src="https://github.com/user-attachments/assets/8e331cc9-c8a3-46c1-bb82-c85d0c9be710" />

On the "Set up vCenter Server VM" 

Tiny deployment -> Select datastore 

* datastore2
* Enable Thin Disk Mode

Configure network settings

<img width="1043" height="825" alt="image" src="https://github.com/user-attachments/assets/50d2063c-0065-413b-bf52-d2b57f3293f5" />

10.0.17.3 -> vCenter record

10.0.17.2 -> VYOS firewall

10.0.17.4 -> dc1 DNS server

