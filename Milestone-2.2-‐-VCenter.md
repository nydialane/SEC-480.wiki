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

## Stage 1

Click **Install**


Continue until the "Vcenter Server deployment target" screen

<img width="1019" height="815" alt="image" src="https://github.com/user-attachments/assets/45ea1968-2dd0-4242-bbe4-477b93e60c63" />

Accept the certificate 

Check that there is a proper connection by doing nslookup against the box

<img width="430" height="81" alt="image" src="https://github.com/user-attachments/assets/8e331cc9-c8a3-46c1-bb82-c85d0c9be710" />

On the "Set up vCenter Server VM" 

Small (DO NOT DO Tiny deployment) -> Select datastore 

* datastore2
* Enable Thin Disk Mode

Configure network settings

<img width="1043" height="825" alt="image" src="https://github.com/user-attachments/assets/50d2063c-0065-413b-bf52-d2b57f3293f5" />

10.0.17.3 -> vCenter record

10.0.17.2 -> VYOS firewall

10.0.17.4 -> dc1 DNS server

Continue Install!

All done... stage 1 -
<img width="941" height="328" alt="image" src="https://github.com/user-attachments/assets/2b83238f-a955-45ad-83ad-103744b041e1" />

## Stage 2

Next ->

<img width="756" height="350" alt="image" src="https://github.com/user-attachments/assets/cdb9a9de-a2c8-4d63-8426-f468c24e76c3" />


<img width="732" height="457" alt="image" src="https://github.com/user-attachments/assets/21adc680-e230-4d3a-a0cd-c9fbd672e3b6" />

Uncheck the box 

<img width="775" height="633" alt="image" src="https://github.com/user-attachments/assets/8e66b1f6-249e-445c-acdf-d8656ca6bbf7" />

Click finish ->

All done, yay!
<img width="927" height="295" alt="image" src="https://github.com/user-attachments/assets/6bc83dcc-60f4-45cd-a341-ee1d327f22ab" />

Navigate to the link it provides at the end of the installation:

<img width="1115" height="823" alt="image" src="https://github.com/user-attachments/assets/fef55c58-2268-4745-b809-78185dae19b7" />

Create a new 480-nydia datacenter

<img width="606" height="310" alt="image" src="https://github.com/user-attachments/assets/55794607-fc7e-444a-9707-00d7e7428501" />

Click 480-datacenter -> add host -> IP address of ESXi server

On connection settings put the credentials used to log into ESXi

Yay server info!

<img width="715" height="385" alt="image" src="https://github.com/user-attachments/assets/cd64695a-ead7-48a7-a5f7-36daa49cb595" />

Click thru Assign License -> Lockdown Mode -> VM location 

Review

<img width="458" height="330" alt="image" src="https://github.com/user-attachments/assets/1ac2d554-30f4-4c03-85a5-fa5910d9836b" />


Yay! Everyone is here!

<img width="889" height="625" alt="image" src="https://github.com/user-attachments/assets/99af2329-51c8-42ea-8a66-dbbce2a4da61" />



