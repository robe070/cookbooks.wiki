**In the `lansa/azure-quickstart-templates` repo.**

To install and/or update the ARM Test Toolkit (TTK) run the script:

      `..\test\Update-ttk.ps1`.

To validate any template in the repo change to the directory where the template is located and run:

      `..\test\validate-template.ps1`.

For example:
```
cd ..\lansa-vmss-windows-autoscale-sql-database
..\test\validate-template.ps1
```

Note that this error may be ignored:
```Powershell
Import-Json : Invalid JSON primitive: .
At C:\Users\Robert.SYD\Documents\GitHub\azure-quickstart-templates\test\arm-ttk\Expand-AzTemplate.ps1:201 char:50
+ ...                 $fileObject.Object = Import-Json $fileObject.FullPath
+                                          ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (C:\Users\Robert...parameters.json:String) [Import-Json], ArgumentException
    + FullyQualifiedErrorId : Import.Json.Failed,Import-Json
```