Access the vCenter Server Management via https://vceneter.nydia.local:5480

* Make sure it is on the correct version

<img width="1262" height="638" alt="image" src="https://github.com/user-attachments/assets/b8f3bb2d-4494-4cca-a1c8-9204091071ec" />

* Through the original vSphere Client page:

<img width="214" height="679" alt="image" src="https://github.com/user-attachments/assets/2db63568-0130-4cc9-a9b6-a5d7a4b334d5" />

* Configuration -> Active Directory Domain -> Join AD

<img width="1284" height="706" alt="image" src="https://github.com/user-attachments/assets/2dbc3447-ca53-4800-8a6f-1eb161eb7ee3" />


* Insert the yourname-adm username and password for AD -> next

<img width="929" height="326" alt="image" src="https://github.com/user-attachments/assets/87252002-bfa9-483c-861b-6939f92c570b" />

* we must reboot the node for the settings to apply

* back to the server management link - > actions -> reboot

* this can take ~10 mins

<img width="1086" height="386" alt="image" src="https://github.com/user-attachments/assets/ce726aa7-f389-4e70-87d1-b25595ea6b07" />


















Sources:

[AD join](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vcenter-configuration/configuring-vcenter-server-using-the-vsphere-client/join-or-leave-an-active-directory-domain.html)


