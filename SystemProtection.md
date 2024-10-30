# SystemProtection

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Required | String | Indicates that the computer restore is enabled or is disabled. | `Present`, `Absent` |
| **DriveLetter** | Key | String | Specifies the drive letter to enable or disable protection on. | |
| **DiskUsage** | Write | SInt32 | Specifies the maximum disk space to use for protection as a percentage. | |
| **Force** | Write | Boolean | Forces desired state to be applied regardless of data loss. Defaults to False. | |

## Description

This resource is used configure System Protection. System
Protection is only applicable to workstation operating
systems. Server operating systems are not supported.

## DiskUsage and Force Parameters

The amount of disk that can be allocated for System Protection
is configurable on a per-drive basis which is why this
resource doesn't accept an array of drives like xWindowsRestore
did.

If you reduce the disk usage for a protected drive, the resource
will try to resize it but VSS could throw an error because you
have to delete checkpoints first. When you set Force to $true,
SystemProtection will attempt the resize and if VSS throws an
error, SystemProtection will delete **all** checkpoints on the
the protected drive and try the resize operation again.

Make sure you fully understand and accept the risks associated
with using the Force parameter.

## Examples

### Example 1

Enables system protection for the C drive using the
default value of 10 percent disk usage.

```powershell
Configuration SystemProtection_EnableDriveC_Config
{
    Import-DSCResource -ModuleName ComputerManagementDsc

    Node localhost
    {
        SystemProtection DriveC
        {
            Ensure      = 'Present'
            DriveLetter = 'C'
        }
    }
}
```

### Example 2

Enables system protection for the C drive and sets
the maximum restore point disk usage to 5 percent.

```powershell
Configuration SystemProtection_EnableDriveC_5Percent_Config
{
    Import-DSCResource -ModuleName ComputerManagementDsc

    Node localhost
    {
        SystemProtection DriveC
        {
            Ensure      = 'Present'
            DriveLetter = 'C'
            DiskUsage   = 5
        }
    }
}
```

### Example 3

Disables system protection for the F drive.

```powershell
Configuration SystemProtection_DisableDriveF_Config
{
    Import-DSCResource -ModuleName ComputerManagementDsc

    Node localhost
    {
        SystemProtection DriveF
        {
            Ensure      = 'Absent'
            DriveLetter = 'F'
        }
    }
}
```

### Example 4

Sets the maximum disk usage for Drive C to 15 percent.
Assumes the current disk usage is configured for a
higher percentage and you want to delete checkpoints.

```powershell
Configuration SystemProtection_ReduceDriveCDiskUsage_Config
{
    Import-DSCResource -ModuleName ComputerManagementDsc

    Node localhost
    {
        SystemProtection DriveC
        {
            Ensure      = 'Present'
            DriveLetter = 'C'
            DiskUsage   = 15
            Force       = $true
        }
    }
}
```

### Example 5

Enables system protection for the C drive using the
default value of 10 percent disk usage and the D
drive with 25 percent disk usage.

```powershell
Configuration SystemProtection_MultiDrive_Config
{
    Import-DSCResource -ModuleName ComputerManagementDsc

    Node localhost
    {
        SystemProtection DriveC
        {
            Ensure      = 'Present'
            DriveLetter = 'C'
            DiskUsage   = 15
        }

        SystemProtection DriveD
        {
            Ensure      = 'Present'
            DriveLetter = 'D'
            DiskUsage   = 25
        }
    }
}
```

