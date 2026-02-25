

```
   function New-Network {
    param (
        [string]$defaultEsxi
    )

    try {
        # Prompt user for vCenter server
        $vcenterServer = Read-Host "Enter vCenter server [$defaultEsxi]"
        if ([string]::IsNullOrWhiteSpace($vcenterServer)) {
            $vcenterServer = $defaultEsxi
        }

        # Connect to vCenter using your module function
        480connect -server $vcenterServer

        # Prompt for ESXi host name, allow default
        $vmhost = Read-Host "Enter ESXi host name [$defaultEsxi]"
        if ([string]::IsNullOrWhiteSpace($vmhost)) {
            $vmhost = $defaultEsxi
        }

        # Verify ESXi host exists
        $esxiObj = Get-VMHost -Name $vmhost -ErrorAction SilentlyContinue
        if (-not $esxiObj) {
            Write-Host "ESXi host '$vmhost' not found in vCenter." -ForegroundColor Red
            return
        }

        # Prompt for new virtual switch name
        $vswitchName = Read-Host "Enter name for new Virtual Switch"
        if ([string]::IsNullOrWhiteSpace($vswitchName)) {
            Write-Host "Virtual Switch name cannot be empty." -ForegroundColor DarkRed
            return
        }

        # Check if switch exists
        $existingSwitch = Get-VirtualSwitch -VMHost $esxiObj -Name $vswitchName -ErrorAction SilentlyContinue
        if ($existingSwitch) {
            Write-Host "Virtual Switch '$vswitchName' already exists." -ForegroundColor Yellow
        }
        else {
            # Create switch
            New-VirtualSwitch -VMHost $esxiObj -Name $vswitchName -ErrorAction Stop
            Write-Host "Virtual Switch '$vswitchName' created successfully." -ForegroundColor Green
        }

        # Prompt for new Portgroup name
        $portgroupName = Read-Host "Enter name for new Portgroup"
        if ([string]::IsNullOrWhiteSpace($portgroupName)) {
            Write-Host "Portgroup name cannot be empty." -ForegroundColor DarkRed
            return
        }

        # Check if Portgroup exists
        $existingPG = Get-VirtualPortGroup -VMHost $esxiObj -Name $portgroupName -ErrorAction SilentlyContinue
        if ($existingPG) {
            Write-Host "Portgroup '$portgroupName' already exists." -ForegroundColor Cyan
        }
        else {
            # Create Portgroup
            New-VirtualPortGroup -VMHost $esxiObj -VirtualSwitch $vswitchName -Name $portgroupName -ErrorAction Stop
            Write-Host "Portgroup '$portgroupName' created successfully." -ForegroundColor Green
        }

        Write-Host "Network configuration complete." -ForegroundColor Green
    }
    catch {
        Write-Host "An error occurred while creating network components." -ForegroundColor DarkRed
        Write-Host $_.Exception.Message -ForegroundColor DarkRed
    }
}
```