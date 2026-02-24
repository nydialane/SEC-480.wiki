# vscode install 

[Guide](https://code.visualstudio.com/docs/setup/linux)

* Using the directions, install the package

<img width="800" height="573" alt="image" src="https://github.com/user-attachments/assets/69b3a9c5-0249-487a-863d-6a4f2c0290ea" />

* its installed...yay!

<img width="441" height="219" alt="image" src="https://github.com/user-attachments/assets/f8379a0b-7763-41b8-8ca6-e6c2c2355da6" />


* Authenticate GitHub and connect

* Create SEC-480 folder and tie repository to that

* Install the vscode powershell extension

Extensions Tab -> search: "powershell" -> install

<img width="350" height="473" alt="image" src="https://github.com/user-attachments/assets/51415117-fe1b-432f-ae70-c3632e7cb854" />

* Configure GitHub some more

<img width="877" height="50" alt="image" src="https://github.com/user-attachments/assets/c811b1b2-db89-4645-88d7-d5a39ac34de6" />

# Build a module (480Utils.psm1) skeleton 

What it needs to do...

* Create a linked or full clone

               - a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone)
               - A linked clone from the "Base" snapshot


* Gather other parameters either interactively (Read-Host) or via your configuration file

               - The esxi server on which this clone is to run

               - The datastore where the clone should be stored

               - It makes sense to ask the user the name of the new clone

* handle errors gracefully


## Organization/Building

`mkdir modules`

`cd modules`

`mkdir 480-utils`

`cd 480-utils`

<img width="514" height="37" alt="image" src="https://github.com/user-attachments/assets/3f41492a-cbcf-4a75-a39c-b541283af124" />

* Go in powershell and create module

`pwsh`

`New-ModuleManifest -Path .\480-utils.psd1 -Author 'nydialane' -CompanyName 'SEC-480-nydia' -RootModule '480-utis.psm1' -Description 'automation module for SEC-480' `

`touch 480-utils.psm1`


<img width="570" height="235" alt="image" src="https://github.com/user-attachments/assets/d85232c1-2e9c-41e6-80a3-a5d6c1d44ca3" />

<img width="498" height="161" alt="image" src="https://github.com/user-attachments/assets/4259b4e4-534c-4f19-b076-fd6bb0bf4a82" />

* Import module

<img width="1056" height="35" alt="image" src="https://github.com/user-attachments/assets/5617b3c1-5579-4ea9-8c46-4954e54a6d53" />

* restart vscode

* call the banner

<img width="366" height="49" alt="image" src="https://github.com/user-attachments/assets/54fd869e-bc4f-40a0-bc05-4da9f6ea728e" />

* create new function to connect to server

<img width="775" height="245" alt="image" src="https://github.com/user-attachments/assets/16cc32b2-72b6-44f5-8c67-0cd67ea09aff" />

* run it with vcenter server info and log in
* try again, it should say already connected

<img width="599" height="161" alt="image" src="https://github.com/user-attachments/assets/717628e7-f8e4-4a01-a1b2-09de97a782ba" />

Move to my code:





