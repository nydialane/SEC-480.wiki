```
function Set-Network {

    # -------------------------------------------
    # Get all VMs and sort alphabetically
    # -------------------------------------------
    $vms = Get-VM | Sort-Object Name

    # If no VMs exist, stop function
    if (-not $vms) {
        Write-Host "No VMs found." -ForegroundColor DarkRed
        return
    }

    # -------------------------------------------
    # Display numbered list of VMs
    # -------------------------------------------
    Write-Host ""
    Write-Host "Available VMs:" -ForegroundColor Cyan

    for ($i = 0; $i -lt $vms.Count; $i++) {
        Write-Host "[$($i+1)] $($vms[$i].Name)"
    }

    # Prompt user to select VM
    $vmSelection = Read-Host "Select VM by number"

    # Validate selection is numeric and in range
    if (-not ($vmSelection -as [int]) -or
        $vmSelection -lt 1 -or
        $vmSelection -gt $vms.Count) {

        Write-Host "Invalid VM selection." -ForegroundColor DarkRed
        return
    }

    # Get selected VM object
    $vm = $vms[$vmSelection - 1]

    # -------------------------------------------
    # Retrieve all network adapters on the VM
    # -------------------------------------------
    $adapters = Get-NetworkAdapter -VM $vm

    # If no adapters exist, stop
    if (-not $adapters) {
        Write-Host "No network adapters found on VM." -ForegroundColor DarkRed
        return
    }

    # -------------------------------------------
    # Display numbered list of adapters
    # -------------------------------------------
    Write-Host ""
    Write-Host "Network Adapters on $($vm.Name):" -ForegroundColor Cyan

    for ($i = 0; $i -lt $adapters.Count; $i++) {
        Write-Host "[$($i+1)] $($adapters[$i].Name) - $($adapters[$i].NetworkName)"
    }

    # Prompt user to select adapter
    $adapterSelection = Read-Host "Select adapter by number"

    # Validate adapter selection
    if (-not ($adapterSelection -as [int]) -or
        $adapterSelection -lt 1 -or
        $adapterSelection -gt $adapters.Count) {

        Write-Host "Invalid adapter selection." -ForegroundColor DarkRed
        return
    }

    # Get selected adapter object
    $adapter = $adapters[$adapterSelection - 1]

    # -------------------------------------------
    # Get available networks (Portgroups)
    # Scoped to the VM's host for accuracy
    # -------------------------------------------
    $networks = Get-VirtualPortGroup -VMHost $vm.VMHost | Sort-Object Name

    if (-not $networks) {
        Write-Host "No networks found." -ForegroundColor DarkRed
        return
    }

    # -------------------------------------------
    # Display numbered list of available networks
    # -------------------------------------------
    Write-Host ""
    Write-Host "Available Networks:" -ForegroundColor Cyan

    for ($i = 0; $i -lt $networks.Count; $i++) {
        Write-Host "[$($i+1)] $($networks[$i].Name)"
    }

    # Prompt user to select network
    $networkSelection = Read-Host "Select network by number"

    # Validate network selection
    if (-not ($networkSelection -as [int]) -or
        $networkSelection -lt 1 -or
        $networkSelection -gt $networks.Count) {

        Write-Host "Invalid network selection." -ForegroundColor DarkRed
        return
    }

    # Get selected network
    $selectedNetwork = $networks[$networkSelection - 1]

    # -------------------------------------------
    # Apply the network change to selected adapter
    # -------------------------------------------
    Set-NetworkAdapter `
        -NetworkAdapter $adapter `
        -NetworkName $selectedNetwork.Name `
        -Confirm:$false

    # -------------------------------------------
    # Confirmation output
    # -------------------------------------------
    Write-Host ""
    Write-Host "Adapter '$($adapter.Name)' on VM '$($vm.Name)' successfully set to network '$($selectedNetwork.Name)'." -ForegroundColor Green
}

```