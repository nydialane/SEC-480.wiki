[GreenMountainCyber](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots)

* Connect

`$vserver="vcenter.range.local"`

`Connect-VIServer($vserver)`

* Source VM

`$vm=Get-VM -Name server.2019.base`

`$snapshot = Get-Snapshot -VM $vm -Name "Base"`

`$vmhost = Get-VMHost -Name "esxi1.range.local"`

`$ds=Get-DataStore -Name BASEVM`

`$linkedname = "{0}.linked" -f $vm.name`

* Create the tempory VM

`$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

`#Create the Full VM`

`$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

`#A new Snap Shot`

`$newvm | new-snapshot -Name "Base"`

`#Cleanup the temporary linked clone`

`$linkedvm | Remove-VM`