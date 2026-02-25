```

 # Test if ESXi host exists in vCenter
    $esxi_test = Get-VMHost -Name $user_esxi -ErrorAction SilentlyContinue
    if (-not $esxi_test) {
        Write-Host "ESXi host '$user_esxi' not found in vCenter. Please enter a valid host." -ForegroundColor DarkRed
    }

} while (-not $esxi_test)

```

```
 # Test if datastore exists in vCenter
    $ds_test = Get-Datastore -Name $user_datastore -ErrorAction SilentlyContinue
    if (-not $ds_test) {
        Write-Host "Datastore '$user_datastore' not found. Please enter a valid datastore." -ForegroundColor DarkRed
    }

} while (-not $ds_test)

```


