

```
     $vcenterServer = Read-Host "Enter vCenter server [$defaultEsxi]"
    if ([string]::IsNullOrWhiteSpace($vcenterServer)) {
        $vcenterServer = $defaultEsxi
    }

    # Connect to vCenter via your 480connect function
    try {
        480connect -server $vcenterServer
    }
    catch {
        Write-Host "Failed to connect to vCenter '$vcenterServer': $($_.Exception.Message)" -ForegroundColor Red
        return
    }


```