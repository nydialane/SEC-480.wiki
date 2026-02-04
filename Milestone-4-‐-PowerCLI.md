[GreenMountainCyber](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots)


Creating a full clone VM from a linked clone -

# Powercli to clone DC1 to make a server2019 base VM

### Connect

`$vserver="vcenter.range.local"`

`Connect-VIServer($vserver)`

### Source VM

* Stores property of VM into the variable

`$vm=Get-VM -Name server.2019.base`

* Pulls snapshot from the name of the snapshot

`$snapshot = Get-Snapshot -VM $vm -Name "Base"`

* is going to store the actual ESXi host properties

`$vmhost = Get-VMHost -Name "esxi1.range.local"`

* ds = datastore, look for the name specifically a folder name

`$ds=Get-DataStore -Name BASEVM`

* sets up a string that says .link and appends the vm, modular way to name a vm

`$linkedname = "{0}.linked" -f $vm.name`

### Create the temporary VM

* all variables set up in the commands above

`$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

### Create the Full VM

`$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

### A new Snap Shot

`$newvm | new-snapshot -Name "Base"`

### Cleanup the temporary linked clone

`$linkedvm | Remove-VM`