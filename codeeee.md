

```
function Connect-480VIServer {

    # if user is already connected, do nothing
    if ($null -ne $global:DefaultVIServer) {
        return
    }

    # load the configuration file (same way cloner does)
    $config = Get-Content $configPath | ConvertFrom-Json
    $defaultServer = $config.vcenter_server

    Write-Host "Not currently connected to a vCenter or ESXi server." -ForegroundColor Cyan
    Write-Host "Enter to use default server: $defaultServer"

    # user can override
    $serverInput = Read-Host "Enter server name (or Enter for default)"

    # nothing entered =  use default
    if ([string]::IsNullOrWhiteSpace($serverInput)) {
        $serverToUse = $defaultServer
    }
    else {
        $serverToUse = $serverInput
    }

    try {
        Connect-VIServer -Server $serverToUse -ErrorAction Stop
        Write-Host "Successfully connected to $serverToUse" -ForegroundColor Green
    }
    catch {
        Write-Host "Connection failed." -ForegroundColor DarkRed
        Write-Host $_.Exception.Message -ForegroundColor DarkRed
    }
}

```