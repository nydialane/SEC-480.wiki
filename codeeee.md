

```
function Connect-480VIServer {

    # check if already connected to server
    if ($null -eq $global:DefaultVIServer) {

        Write-Host "Not connected to a vCenter or ESXi server." -ForegroundColor Cyan
        
        $server = Read-Host "Enter vCenter or ESXi server name or IP"

        try {
            Connect-VIServer -Server $server -ErrorAction Stop
            Write-Host "Successfully connected to $server" -ForegroundColor Green
        }
        catch {
            Write-Host "Connection failed." -ForegroundColor DarkRed
            Write-Host $_.Exception.Message -ForegroundColor DarkRed
            return
        }
    }
}

```