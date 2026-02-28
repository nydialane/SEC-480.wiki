```

function Stop-480VM {

    Connect-480VIServer

    $vms = Get-VM

    if (-not $vms) {
        Write-Host "No VMs found." -ForegroundColor DarkRed
        return
    }

    Write-Host ""
    Write-Host "Available VMs:" -ForegroundColor Cyan

    for ($i = 0; $i -lt $vms.Count; $i++) {
        Write-Host "[$($i+1)] $($vms[$i].Name) - $($vms[$i].PowerState)"
    }

    $selection = Read-Host "Select VM number to stop"

    if (-not ($selection -as [int]) -or 
        $selection -lt 1 -or 
        $selection -gt $vms.Count) {

        Write-Host "Invalid selection." -ForegroundColor DarkRed
        return
    }

    $vm = $vms[$selection - 1]

    if ($vm.PowerState -eq "PoweredOff") {
        Write-Host "VM '$($vm.Name)' is already powered off." -ForegroundColor Yellow
    }
    else {
        Stop-VM -VM $vm -Confirm:$false
        Write-Host "VM '$($vm.Name)' stopped successfully." -ForegroundColor Green
    }
}

```