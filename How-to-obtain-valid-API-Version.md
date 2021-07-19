> `PS C:\WINDOWS\system32> ((Get-AzResourceProvider -ProviderNamespace Microsoft.Network).ResourceTypes | Where-OBject ResourceTypeName -eq publicIPAddresses).apiversions`

> `2019-12-01`

This is the first problem, the Provider of the resource is `Microsoft.Sql`. And the type is `servers`

> I noticed below apiversions and i added latest apiversions in azuredeploy.json file where we are getting errors and i fix it sucessfully.

This is the second problem, the ARM TTK is only checking the date is less than 2 years. It is not validating that it is correct for the resource. It presumes you've deployed the template successfully.

Which leads to the third problem, if you deployed the template you did not choose `new` database. So the resource you changed was not used because its conditioned on `new` database. The pipeline uses `new` database so it found the error. Its not just in `US East` that this error occurs.

And now I've noticed where you originally obtained `2014-04-01` - the VS Code tool tips. These are out of date. The same list as the ARM TTK test provides. Or maybe you obtained them from there - which you were told not to. Never use them. Always use the cmdlet. Always use the latest that the cmdlet lists.

