```
# Convert input to integer
if (-not [int]::TryParse($selection, [ref]$index)) {
    Write-Host "Invalid VM selection. Must be a number." -ForegroundColor DarkRed
    return
}

# Validate range
if ($index -lt 1 -or $index -gt $vms.Count) {
    Write-Host "Invalid VM selection. Number out of range." -ForegroundColor DarkRed
    return
}


```