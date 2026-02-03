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

On the "Set up vCenter Server VM" 