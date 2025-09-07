# WN10-CC-000185---The-default-autorun-mitigation-using-Powershell.


#  Powershell mitigatiton for :WN10-CC-000185 - The default autorun behavior must be configured to prevent autorun commands
#Define the registry path and value
$regPath = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer"
$valueName = "NoDriveTypeAutoRun"
$valueData = 0xFF

# Check if the registry path exists, if not, create it.
if (-not (Test-Path -Path $regPath)) {
    Write-Host "Registry path does not exist. Creating it now..."
    New-Item -Path $regPath -Force | Out-Null
}

try {
    # Set the registry key to disable Autorun for all drive types
    Write-Host "Setting registry key to disable Autorun..."
    Set-ItemProperty -Path $regPath -Name $valueName -Value $valueData -Type DWord -Force
    
    # Confirm the change
    Write-Host "The 'NoDriveTypeAutoRun' registry value has been set to 0xFF."
    Write-Host "Autorun is now disabled for all drives on this system."

    # Verify the change by getting the item property
    $currentValue = (Get-ItemProperty -Path $regPath -Name $valueName).$valueName
    Write-Host "Current value of $valueName is: $currentValue"

    # You can also apply this to the current user hive if needed, though the HKLM is for system-wide policy
    # $regPathUser = "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer"
    # Set-ItemProperty -Path $regPathUser -Name $valueName -Value $valueData -Type DWord -Force

} catch {
    Write-Error "Failed to set the registry value. Please ensure you are running as an administrator."
     Write-Error $_.Exception.Message
}
