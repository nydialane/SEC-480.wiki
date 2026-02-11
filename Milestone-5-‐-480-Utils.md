# vscode install 

[Guide](https://code.visualstudio.com/docs/setup/linux)

* Using the direction, install the package

<img width="800" height="573" alt="image" src="https://github.com/user-attachments/assets/69b3a9c5-0249-487a-863d-6a4f2c0290ea" />

* its installed...yay!

<img width="441" height="219" alt="image" src="https://github.com/user-attachments/assets/f8379a0b-7763-41b8-8ca6-e6c2c2355da6" />


* Authenticate GitHub and connect

* Create SEC-480 file and tie repository to that

* Install the vscode powershell extension

Extensions Tab -> search: "powershell" -> install

<img width="350" height="473" alt="image" src="https://github.com/user-attachments/assets/51415117-fe1b-432f-ae70-c3632e7cb854" />

* Configure GitHub some more

<img width="877" height="50" alt="image" src="https://github.com/user-attachments/assets/c811b1b2-db89-4645-88d7-d5a39ac34de6" />

# Build a module (480Utils.psm1) skeleton that contains scripts to do the following...

* Create a linked or full clone

               - a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone)
               - A linked clone from the "Base" snapshot


* Gather other parameters either interactively (Read-Host) or via your configuration file

               - The esxi server on which this clone is to run

               - The datastore where the clone should be stored

               - It makes sense to ask the user the name of the new clone

* handle errors gracefully











