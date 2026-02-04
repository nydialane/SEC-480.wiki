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


* Add Identity Source

<img width="870" height="449" alt="image" src="https://github.com/user-attachments/assets/091aa2fa-21ab-43b9-bae1-4b8c08074cdd" />
 
* select domain -> set as default -> okay

<img width="883" height="301" alt="image" src="https://github.com/user-attachments/assets/11e03ec5-e138-42ef-aac4-eb85f0239664" />

* Make sure vCenter and AD environment to make sure they are synching to the same NTP server

<img width="1030" height="270" alt="image" src="https://github.com/user-attachments/assets/f8369dfd-ee73-4898-a6ba-57d06a05e1b2" />

* Add yourname.local Domain Admins to the vCenter Administrators group

Singles sign on -> Groups -> Administrators -> Add Members

<img width="1368" height="673" alt="image" src="https://github.com/user-attachments/assets/e4f9e35d-ccec-4f79-b7ac-007f798af040" />

switch to the yourname.local domain to search for the -adm account + domain admins

<img width="853" height="709" alt="image" src="https://github.com/user-attachments/assets/606449a0-1fdd-4804-87e1-ad71604ee1c1" />

<img width="847" height="388" alt="image" src="https://github.com/user-attachments/assets/9c1339c7-81e5-4ee6-b95d-576e52a4d9d4" />


* Configure timezone on AD 

`w32tm /config /manaualpeerlist:"pool.ntp.org" /syncfromflags:manual /update'

`net stop w32time`

`net start w32time`

`w32tm /resync`

* Sign in using your domain admin

<img width="424" height="399" alt="image" src="https://github.com/user-attachments/assets/557d1dc0-a0b2-4261-a20f-b0b5cdcf3f15" />

<img width="1501" height="720" alt="image" src="https://github.com/user-attachments/assets/f53760e6-fb56-4abb-9717-b443ced62f9c" />


## Sources:

[AD join](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vcenter-configuration/configuring-vcenter-server-using-the-vsphere-client/join-or-leave-an-active-directory-domain.html)

[Windows time service tool](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings?tabs=config)
