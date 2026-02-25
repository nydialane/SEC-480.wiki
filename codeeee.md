new network

```
function New-Network {

    # Display header
    Write-Host -BackgroundColor Green -ForegroundColor Blue "Starting creation of virtual switch and portgroup..."

    try {

        # get ESXi host name
        $vmhost = Read-Host "Enter ESXi host name"

        # Attempt to retrieve the host object
        # if host is invalid then -ErrorAction Stop forces the catch block 
        $hostObj = Get-VMHost -Name $vmhost -ErrorAction Stop


        # get virtual switch name
        $vswitchName = Read-Host "Enter name for new Virtual Switch"

        # see if switch already exists
        $existingSwitch = Get-VirtualSwitch -VMHost $hostObj -Name $vswitchName -ErrorAction SilentlyContinue

        if ($null -ne $existingSwitch) {
            # switch already exists
            Write-Host "Virtual Switch '$vswitchName' already exists." -ForegroundColor Yellow
        }
        else {
            # make new virtual switch
            New-VirtualSwitch -VMHost $hostObj -Name $vswitchName -ErrorAction Stop
            Write-Host "Virtual Switch '$vswitchName' created successfully." -ForegroundColor Green
        }


        # get portgroup name
        $portgroupName = Read-Host "Enter name for new Portgroup"

        # see if portgroup already exists
        $existingPG = Get-VirtualPortGroup -VMHost $hostObj -Name $portgroupName -ErrorAction SilentlyContinue

        if ($null -ne $existingPG) {
            # Portgroup already exists
            Write-Host "Portgroup '$portgroupName' already exists." -ForegroundColor Cyan
        }
        else {
            # make new portgroup attached to the specified switch
            New-VirtualPortGroup -VirtualSwitch $vswitchName `
                                 -Name $portgroupName `
                                 -VMHost $hostObj `
                                 -ErrorAction Stop

            Write-Host "Portgroup '$portgroupName' created successfully." -ForegroundColor Green
        }

        # end message
        Write-Host "Network configuration complete." -ForegroundColor Green
    }

    catch {
        # catches any errors (invalid host, creation failure, and more)
        Write-Host "An error occurred while creating network components." -ForegroundColor DarkRed
        Write-Host $_.Exception.Message -ForegroundColor DarkRed
    }
}
```

Ip 

```
function Get-IP {

    # Display header
   Write-Host -BackgroundColor Green -ForegroundColor Blue "Starting process for retrieval of  IP and MAC Address"

    try {

        # get VM name
        $vmName = Read-Host "Enter VM name"

        # get VM object
        # if host is invalid then -ErrorAction Stop forces the catch block
        $vm = Get-VM -Name $vmName -ErrorAction Stop


        # check VMware tools status
        # grab IP addresses via VMware Tools
        if ($vm.ExtensionData.Guest.ToolsStatus -ne "toolsOk") {
            Write-Host "VMware Tools may not be running. IP may not be available." -ForegroundColor Cyan
        }


        # get first network adapter from the VM
        $adapter = Get-NetworkAdapter -VM $vm -ErrorAction Stop | Select-Object -First 1

        # make sure adapter actually exists
        if ($null -eq $adapter) {
            Write-Host "No network adapters found on VM." -ForegroundColor DarkRed
            return
        }

        # keep the MAC address
        $mac = $adapter.MacAddress


        # get IP addresses - could grab more than one
        # take only the first
        $ip = $vm.Guest.IPAddress | Select-Object -First 1

        # alert if no IP found 
        if ($null -eq $ip) {
            $ip = "No IP Address Found"
        }


        # display results
        Write-Host "---------------"
        Write-Host "VM Name: $vmName" -ForegroundColor Green
        Write-Host "MAC Address: $mac"
        Write-Host "IP Address: $ip"
    }

    catch {
        # catches any errors (invalid host, creation failure, and more)
        Write-Host "An error occurred while getting VM network info." -ForegroundColor DarkRed
        Write-Host $_.Exception.Message -ForegroundColor DarkRed
    }
}
```