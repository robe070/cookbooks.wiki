All Application Gateways, VMSS and VMs which are running at 9 pm IST are stopped automatically.

This is a failsafe process to reduce costs, but stacks should be deleted before Close of Business (COB) every day.

There is one exception to this automatic stopping. All those resources which are tagged with ShutdownPolicy=excluded or are already part of a DevTestLabs schedule will be excluded, and will be left running.

I have published these scripts to the Powershell Gallery so you may use them on future Azure projects.

The scripts are named as follows:
```
Automation/StopStartAppGW
Automation/StopStartVMSS
Automation/StopStartVM
```

Each of them takes a resource group as the first parameter and either STOP or START for the Action parameter.