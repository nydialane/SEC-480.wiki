

```
   try {

        # Get all VMs and sort by name
        $vms = Get-VM | Sort-Object Name

        if ($null -eq $vms -or $vms.Count -eq 0) {
            Write-Host "No VMs found." -ForegroundColor DarkRed
            return
        }

        # Display numbered list
        Write-Host ""
        for ($i = 0; $i -lt $vms.Count; $i++) {
            Write-Host "[$($i + 1)] $($vms[$i].Name)"
        }

        Write-Host ""

        # Prompt user to select number
        $selection = Read-Host "Select a VM by number"

        # Validate input
        if (-not ($selection -as [int])) {
            Write-Host "Invalid selection. Must be a number." -ForegroundColor DarkRed
            return
        }

        $index = [int]$selection - 1

        if ($index -lt 0 -or $index -ge $vms.Count) {
            Write-Host "Selection out of range." -ForegroundColor DarkRed
            return
        }

        # Get selected VM
        $vm = $vms[$index]

```