```
# Try to cast to integer safely
try {
    $index = [int]$selection
}
catch {
    Write-Host "Invalid selection. Must be a number." -ForegroundColor DarkRed
    return
}

# Validate range
if ($index -lt 1 -or $index -gt $vms.Count) {
    Write-Host "Invalid VM selection. Number out of range." -ForegroundColor DarkRed
    return
}

```