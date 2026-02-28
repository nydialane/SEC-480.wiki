```
function Set-Network {

    # --- Step 1: Retrieve all VMs ---
    $vms = Get-VM

    # Handle empty vCenter
    if (-not $vms) {
        Write-Host "No VMs found in vCenter." -ForegroundColor DarkRed
        return
    }

    # --- Step 2: Display VMs for selection ---
    Write-Host "Available VMs:" -ForegroundColor Cyan
    for ($i = 0; $i -lt $vms.Count; $i++) {
        Write-Host "[$($i+1)] $($vms[$i].Name)"
    }

    # Prompt user to pick a VM by number
    $selection = Read-Host "Select a VM by number"

    # --- Step 3: Validate VM selection ---
    if (-not ($selection -as [int]) -or $selection -lt 1 -or $selection -gt $vms.Count) {
        Write-Host "Invalid VM selection." -ForegroundColor DarkRed
        return
    }

    $vm = $vms[$selection - 1]

    # --- Step 4: Retrieve all network adapters on the selected VM ---
    $adapters = Get-NetworkAdapter -VM $vm -ErrorAction SilentlyContinue

    if (-not $adapters -or $adapters.Count -eq 0) {
        Write-Host "No network adapters found on VM '$($vm.Name)'." -ForegroundColor DarkRed
        return
    }

    # --- Step 5: Display all available networks ---
    $networks = Get-VirtualNetwork

    if (-not $networks -or $networks.Count -eq 0) {
        Write-Host "No networks found in vCenter." -ForegroundColor DarkRed
        return
    }

    Write-Host "Available Networks:" -ForegroundColor Cyan
    for ($j = 0; $j -lt $networks.Count; $j++) {
        Write-Host "[$($j+1)] $($networks[$j].Name)"
    }

    # --- Step 6: Loop through each adapter and allow user to set network ---
    foreach ($adapter in $adapters) {

        Write-Host ""
        Write-Host "Adapter '$($adapter.Name)' on VM '$($vm.Name)'" -ForegroundColor Yellow

        # Prompt user to pick network
        $netSelection = Read-Host "Select network number to assign to this adapter"

        # Validate network selection
        if (-not ($netSelection -as [int]) -or $netSelection -lt 1 -or $netSelection -gt $networks.Count) {
            Write-Host "Invalid network selection. Skipping adapter '$($adapter.Name)'." -ForegroundColor DarkRed
            continue
        }

        $selectedNetwork = $networks[$netSelection - 1]

        # --- Step 7: Try to set the network (runtime error handling) ---
        try {
            Set-NetworkAdapter `
                -NetworkAdapter $adapter `
                -NetworkName $selectedNetwork.Name `
                -Confirm:$false -ErrorAction Stop

            Write-Host "Adapter '$($adapter.Name)' successfully set to network '$($selectedNetwork.Name)'." -ForegroundColor Green
        }
        catch {
            Write-Host "Failed to set adapter '$($adapter.Name)' to network '$($selectedNetwork.Name)'." -ForegroundColor DarkRed
            Write-Host $_.Exception.Message -ForegroundColor DarkRed
        }
    }

    Write-Host ""
    Write-Host "Network assignment process complete for VM '$($vm.Name)'." -ForegroundColor Green
}

```