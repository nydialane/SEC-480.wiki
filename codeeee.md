```
function Start-480VM {

    Connect-480VIServer

    $vmName = Read-Host "Enter VM name to start"

    if ([string]::IsNullOrWhiteSpace($vmName)) {
        Write-Host "VM name cannot be empty." -ForegroundColor DarkRed
        return
    }

    $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue

    if (-not $vm) {
        Write-Host "VM '$vmName' not found." -ForegroundColor DarkRed
        return
    }

    if ($vm.PowerState -eq "PoweredOn") {
        Write-Host "VM '$vmName' is already powered on." -ForegroundColor Yellow
    }
    else {
        Start-VM -VM $vm -Confirm:$false
        Write-Host "VM '$vmName' started successfully." -ForegroundColor Green
    }
}

```

```
function Stop-480VM {

    $vmName = Read-Host "Enter name of VM you would like to stop"

    if ([string]::IsNullOrWhiteSpace($vmName)) {
        Write-Host "VM name cannot be empty." -ForegroundColor DarkRed
        
    }

    $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue

    if (-not $vm) {
        Write-Host "VM '$vmName' not found." -ForegroundColor DarkRed
        return
    }

    if ($vm.PowerState -eq "PoweredOff") {
        Write-Host "VM '$vmName' is already powered off." -ForegroundColor Yellow
    }
    else {
        Stop-VM -VM $vm -Confirm:$false
        Write-Host "VM '$vmName' stopped successfully." -ForegroundColor Green
    }
}

```