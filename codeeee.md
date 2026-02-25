

```
     # Validate that the ESXi host exists
    $esxiObj = Get-VMHost -Name $vmhost -ErrorAction SilentlyContinue
    if (-not $esxiObj) {
        Write-Host "ESXi host '$vmhost' not found in vCenter." -ForegroundColor Red
        return
    }
```