#### [Checklist] Cookbooks Commit CheckList
1. If conditions are used or modified, Add braces around multiple conditions
```Powershell
if ( (Test-Path $licenseFile_) -or ($Cloud -eq 'Azure') )
```
2. Replace `Write-Output` with `Write-Host` and Pipe command line without variable using `| Out-Default | Write-Host`. 
3. If there is `| Out-xxx` on the end of a `Write-xxx` command, remove it.
3. Replace `| Out-Host` with `| Out-Default | Write-Host`
3. Use Four Spaces for Indentation and NOT TABS.
4. Always use Parameters Validate Set when prompting for inputs.
```Powershell
Param(
    [Parameter(Mandatory=$true)] [String] $ImgName,
    [Parameter(Mandatory=$true)] [ValidateSet("Azure","AWS")] [String] $CloudName
)
```
5. Attach the output for review, which may involve running a script or the final output after running the script.
6. Add CCS Commit Id in the commits
7. Specify Version Number in Modules whenever adding a module

#### [Checklist] Pester 
1. scripts with Pester tests should end with `.Tests.ps1`