#### [Checklist] Cookbooks Commit CheckList
1. If conditions are used or modified, Add braces around multiple conditions
```Powershell
if ( (Test-Path $licenseFile_) -or ($Cloud -eq 'Azure') ) {
```
2. Replace `Write-Output` with `Write-Host` and Pipe command line without variable using `| Out-Default | Write-Host`. 
31. If there is `| Out-xxx` on the end of a `Write-xxx` command, remove it.
32. Replace `| Out-Host` with `| Out-Default | Write-Host`
33. Use Four Spaces for Indentation and NOT TABS.
4. Always use Parameters Validate Set when prompting for inputs.
```Powershell
Param(
    [Parameter(Mandatory=$true)] [String] $ImgName,
    [Parameter(Mandatory=$true)] [ValidateSet("Azure","AWS")] [String] $CloudName
)
```
7. Always put the opening brace of a script block on the end of the previous line. Here is the [explanation](https://stackoverflow.com/questions/47026419/does-powershell-require-the-opening-curly-brace-of-a-script-block-to-be-on-the-s)  as to why you sometimes must do it. For consistency its been made mandatory. Not just witin Powershell but also with Pester tests which are fundamentally reliant on script blocks and require the brace on the end of the previous line.
```Powershell
        foreach ( $JSMInstance in $JSM) {
            # $JSMInstance.PathName
            if ( $JSMInstance.PathName -eq $JSMPath) {
                Write-Host( "$(Log-Date) JSM Service details:")
                break
            }
        }
```
8. Attach the output for review, which may involve running a script or the final output after running the script.
6. Prefix every git commit comment with the CCS Id (163279)
7. Specify Version Number in Modules whenever adding a module

#### [Checklist] Pester 
1. scripts with Pester tests should end with `.Tests.ps1`
2. Always put the opening brace of a script block on the end of the previous line. See [Cookbooks Commit Checklist](https://github.com/robe070/cookbooks/wiki/Developer-Checklist#checklist-cookbooks-commit-checklist)  for more explanation.