## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the name of the repository to manage. | |
| **Credential** | Write | System.Management.Automation.PSCredential | Specifies credentials of an account that has rights to register a repository. | |
| **Default** | Write | System.Boolean | Specifies whether to set the default properties for the default PSGallery PSRepository. Default may only be used in conjunction with a PSRepositoryResource named PSGallery. The properties SourceLocation, ScriptSourceLocation, PublishLocation, ScriptPublishLocation, Credential, and PackageManagementProvider may not be used in conjunction with Default. When the Default parameter is used, properties are not enforced when PSGallery properties are changed outside of Dsc. | |
| **Ensure** | Write | Ensure | If the repository should be present or absent on the server being configured. Default values is 'Present'. | `Present`, `Absent` |
| **InstallationPolicy** | Write | System.String | Specifies the installation policy. Valid values are 'Trusted' or 'Untrusted'. The default value is 'Untrusted'. | `Untrusted`, `Trusted` |
| **PackageManagementProvider** | Write | System.String | Specifies a OneGet package provider. Default value is 'NuGet'. | |
| **Proxy** | Write | System.String | Specifies the URI of the proxy to connect to this PSResourceRepository. | |
| **ProxyCredential** | Write | System.Management.Automation.PSCredential | Specifies the Credential to connect to the PSResourceRepository proxy. | |
| **PublishLocation** | Write | System.String | Specifies the URI of the publish location. For example, for NuGet-based repositories, the publish location is similar to http://someNuGetUrl.com/api/v2/Packages. | |
| **ScriptPublishLocation** | Write | System.String | Specifies the URI for the script publish location. | |
| **ScriptSourceLocation** | Write | System.String | Specifies the URI for the script source location. | |
| **SourceLocation** | Write | System.String | Specifies the URI for discovering and installing modules from this repository. A URI can be a NuGet server feed, HTTP, HTTPS, FTP or file location. | |
| **Reasons** | Read | CMReason[] | Returns the reason a property is not in desired state. | |

## Description



## Examples

### Example 1

This configuration adds the PSGallery PSRepository to a machine

```powershell
configuration Register_PSGallery_Present
{
    Import-DscResource -ModuleName 'ComputerManagementDsc'

    node localhost
    {
        PSResourceRepository 'Register PSGallery PSRepository'
        {
            Name    = 'PSGallery'
            Ensure  = 'Present'
            Default = $true
        }
    }
}
```

### Example 2

This configuration adds the PSRepository named MyPSRepository to a machine

```powershell
configuration Register_PSRepository_Present
{
    Import-DscResource -ModuleName 'ComputerManagementDsc'

    node localhost
    {
        PSResourceRepository 'Register MyPSRepository PSRepository'
        {
            Name                      = 'MyPSRepository'
            SourceLocation            = 'https://www.mypsrepository.com/api/v2'
            ScriptSourceLocation      = 'https://www.mypsrepository.com/api/v2/package/'
            PublishLocation           = 'https://www.mypsrepository.com/api/v2/items/psscript'
            ScriptPublishLocation     = 'https://www.mypsrepository.com/api/v2/package/'
            InstallationPolicy        = 'Trusted'
            PackageManagementProvider = 'NuGet'
        }
    }
}
```

### Example 3

This configuration removes the PSGallery PSRepository from a machine

```powershell
configuration Repository_Absent
{
    Import-DscResource -ModuleName 'ComputerManagementDsc'

    node localhost
    {
        PSResourceRepository 'Remove PSGallery PSRepository'
        {
            Name           = 'PSGallery'
            Ensure         = 'Absent'
        }
    }
}
```


