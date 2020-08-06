**In the `lansa/azure-quickstart-templates` repo.**

To install and/or update the ARM Test Toolkit (TTK) run the script `.\test\Update-ttk.ps1` with the current directory set to `.\test`.

To validate any template in the repo change to the directory where the template is located and run `.\test\validate-template.ps1`

For example:
```
cd ..\lansa-vmss-windows-autoscale-sql-database
.\test\validate-template.ps1
```