# Welcome to the xComputerManagement wiki

Here you will find all the information you need to make use of the xComputerManagement
DSC resources, including details of the resources that are available, current
capabilities and known issues, and information to help plan a DSC based
implementation of xComputerManagement.

Please leave comments, feature requests, and bug reports in then
[issues section](../issues) for this module.

## Getting started

To get started download xComputerManagement from the [PowerShell Gallery](http://www.powershellgallery.com/packages/xComputerManagement/)
and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

```powershell
Find-Module -Name xComputerManagement -Repository PSGallery | Install-Module
```

To confirm installation, run the below command and ensure you see the xComputerManagement
DSC resources available:

```powershell
Get-DscResource -Module xComputerManagement
```

## Included resources

- [xComputer](xComputer)
- [xOfflineDomainJoin](xOfflineDomainJoin)
- [xPowerPlan](xPowerPlan)
- [xScheduledTask](xScheduledTask)
- [xVirtualMemory](xVirtualMemory)
