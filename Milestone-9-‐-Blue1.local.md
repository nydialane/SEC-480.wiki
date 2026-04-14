# 9.1 Server Linked Clone & Static IP

* create a linked clone of the 2019 Windows server base - name it dc-blue1

<img width="462" height="318" alt="image" src="https://github.com/user-attachments/assets/a611723a-f358-4f76-badf-e5fc522fdbfb" />

* start the vm

<img width="380" height="83" alt="image" src="https://github.com/user-attachments/assets/691b982f-6c47-430e-9f24-6054dfc792cf" />


* new function for static IP assignment

```
function Set-WindowsIP([string] $vmName, [string] $ip, [string] $subnet, [string] $gateway, [string] $dns, [string] $guestUser) {

    do {
        $vm = Get-VM -Name $vmName -ErrorAction SilentlyContinue
        if (-not $vm) {
            Write-Host -ForegroundColor Red "VM '$vmName' not found. Try again."
            $vmName = Read-Host "Enter VM name"
        }
    } while (-not $vm)

    $securePass = Read-Host "Enter guest password for '$vmName'" -AsSecureString
    $plainPass = [System.Net.NetworkCredential]::new("", $securePass).Password

    $script = "netsh interface ip set address name=`"Ethernet0`" static $ip $subnet $gateway`nnetsh interface ip set dns name=`"Ethernet0`" static $dns"

    Invoke-VMScript -VM $vm -ScriptText $script -GuestUser $guestUser -GuestPassword $plainPass -ScriptType Bat
    Write-Host -ForegroundColor Green "Static IP $ip set on '$vmName'."
}
```