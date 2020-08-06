The below scripts verifies the validation policy using the ARM TTK
1. Download TTK and expand files
2. Run Best Practice tests

```
# Define Variables
$(SourceDirectory) = 'D:\LansaCloud\azure-quickstart-templates\'
$(ttk.folder) = $(SourceDirectory)\test_ttk
$(ttk.asset.filename) = 'AzTemplateToolKit.zip'

# Download TTK & Expand Files
New-Item -Path $(ttk.folder) -ItemType Directory -verbose
Invoke-WebRequest -Uri "https://github.com/Azure/azure-quickstart-templates/releases/download/marketplace/AzTemplateToolKit.zip" -OutFile "$(ttk.folder)\$(ttk.asset.filename)" -verbose

# Expand the TTK files
Get-ChildItem "$(ttk.folder)" -Recurse
Write-Host "Expanding files..."
Expand-Archive -Path "$(ttk.folder)\*.zip" -DestinationPath "$(ttk.folder)" -Verbose
Write-Host "Expanded files found:"
Get-ChildItem "$(ttk.folder)" -Recurse

# set this to a folder in the repo that contains the template
$fullpath = "$SourceDirectory\ARM\lansa-vmss-windows-autoscale-sql-database\Templates"

# Run Best Practice Tests
Import-Module $(ttk.folder)/arm-ttk/arm-ttk.psd1 -Verbose
$testOutput = @(Test-AzTemplate -TemplatePath "$(sample.folder)")

$testOutput 

if ($testOutput | ? {$_.Errors }) {
   exit 1 
} else {
   exit 0
} 
```