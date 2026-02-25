

```
  function New-Network([string]$defaultEsxi, [string]$defaultVCenter) {

    try {
        # --- Prompt for vCenter server ---
        $vcenterServer = Read-Host "Enter vCenter server [$defaultVCenter]"
        if ([string]::IsNullOrWhiteSpace($vcenterServer)) {
            $vcenterServer = $defaultVCenter
        }

        # Connect to vCenter
        480connect -server $vcenterServer

        # --- Prompt for ESXi host ---
        do {
            $vmhost = Read-Host "Enter ESXi host [$defaultEsxi]"
            if ([string]::IsNullOrWhiteSpace($vmhost)) {
                $vmhost = $defaultEsxi
            }

            # Validate host exists
            $esxiObj = Get-VMHost -Name $vmhost -ErrorAction SilentlyContinue
            if (-not $esxiObj) {
                Write-Host "ESXi host '$vmhost' not found in vCenter. Please enter a valid host." -ForegroundColor DarkRed
            }

        } while (-not $esxiObj)

        # --- Prompt for Virtual Switch ---
        $vswitchName = Read-Host "Enter name for new Virtual Switch"
        if ([string]::IsNullOrWhiteSpace($vswitchName)) {
            Write-Host "Virtual Switch name cannot be empty." -ForegroundColor DarkRed
            return
        }

        # Check if switch already exists
        $existingSwitch = Get-VirtualSwitch -VMHost $esxiObj -Name $vswitchName -ErrorAction SilentlyContinue
        if ($existingSwitch) {
            Write-Host "Virtual Switch '$vswitchName' already exists." -ForegroundColor Yellow
        } else {
            New-VirtualSwitch -VMHost $esxiObj -Name $vswitchName -ErrorAction Stop
            Write-Host "Virtual Switch '$vswitchName' created successfully." -ForegroundColor Green
        }

        # --- Prompt for Portgroup ---
        $portgroupName = Read-Host "Enter name for new Portgroup"
        if ([string]::IsNullOrWhiteSpace($portgroupName)) {
            Write-Host "Portgroup name cannot be empty." -ForegroundColor DarkRed
            return
        }

        # Check if portgroup exists
        $existingPG = Get-VirtualPortGroup -VMHost $esxiObj -Name $portgroupName -ErrorAction SilentlyContinue
        if ($existingPG) {
            Write-Host "Portgroup '$portgroupName' already exists." -ForegroundColor Cyan
        } else {
            New-VirtualPortGroup -VirtualSwitch $vswitchName -VMHost $esxiObj -Name $portgroupName -ErrorAction Stop
            Write-Host "Portgroup '$portgroupName' created successfully." -ForegroundColor Green
        }

        Write-Host "Network configuration complete." -ForegroundColor Green

    } catch {
        Write-Host "An error occurred while creating network components." -ForegroundColor DarkRed
        Write-Host $_.Exception.Message -ForegroundColor DarkRed
    }
}

```