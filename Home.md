# Welcome to the AzureDscPullServerExtension wiki

This is a VSTS build and release extension which allows you to publish PowerShell Desired State Configuration (DSC) configurattions to an Azure Automation pull server and then compile those configurations.

The extension contains 2 tasks, Deploy Azure DSC Configuration and Compile Azure DSC MOF.

## Deploy Azure DSC Coniguration

This task will find all DSC Configurations under a specified path and perform the following actions:

* Publish each configuration to the target Azure Automation account (overwriting existing if specified)
* Parse each configuration for the required DSC Resources and then:
  * Download the resources to a temporary location
  * Zip each modules version name folder (see note 1 for details)
  * Upload each zip to an Azure storage account specified
  * Publish the zip files into Azure Automation from the storage account.

The parsing of the DSC resources required looks for instances of the Import-DscResource command used in each configuration. It will use whichever module version is specified along with the module name, if no version is specified then it will assume the latest available version. The modules will be downloaded from the first available repository that contains the required version, this could be the PSGallery or another source depending on which account is running the task and what is configured for it.

*Note 1*: The zip file is generated using the module version folder due to the Azure Automation agents currently running PowerShell v4, which does not support the module structure found in v5 onwards. Azure Automation will correctly detect the version of a publish resource based on the psd1 file within that folder.

## Compile Azure DSC MOF

This task will trigger compilation jobs on Azure Automation DSC Configurations. As there can be a number of available configurations to compile and a range of parameters than could be passed into each of these, sometimes include Configuration Data, we need to have a dynamic approach to specifying these things and therefore the task uses a "configuration parameters" file, either in json or psd1 format.

The configuration parameters file has a few caveats to its layout:

* The root node must be called Configuration.
* The Configuration node must be an array of objects (json) or hashtables (psd1).
* Each nested object or hashtable must have a ConfigurationName property, which is the configuration it applies to.
* Each nested object or hashtable can have a ConfigurationData proeprty, which is the name of the configuration data file which applies to this configuration.
* The ConfigurationData property should just be the file name as the task will find it based on the path specified in the task.
* Each nested object or hashtable can have any number of properties to be passed into the configuration.
* Any credentials that need to be passed into a configuration should just use the name of the Credential stored in Azure Automation.
* Currently there is no support for ConfigurationName to be '*' or other wildcards. Support for this is coming in a future release.

Example configuration parameter files are below. The parameters could be tokens that are replaced at release time by release variables (there are various tasks for this in the marketplace), this would allow passing in environment specific values at run time and prevent those values being stored directly in source control. This is especially useful for the names of credentials store in Azure Automation or any other values which might be considered secret.

Json Format:

```json
{
    "Configuration": [
        {
            "Credential":  "AdminCredential",
            "ConfigurationName":  "SQLServer",
            "EnvPrefix":  "test",
            "ConfigurationData":  "Generic-WebServer.psd1"
        },
        {
            "Credential":  "AdminCredential",
            "ConfigurationName":  "WebServer",
            "EnvPrefix":  "test",
            "ConfigurationData":  "Generic-WebServer.psd1"
        }
    ]
}
```

PSD1 Format:

```PowerShell
@{
    Configuration = @(
        @{
            ConfigurationName = 'SQLServer'
            ConfigurationData = 'Generic-WebServer.psd1'

            Credential = 'AdminCredential'
            EnvPrefix = 'test'
        }
        @{
            ConfigurationName = 'WebServer'
            ConfigurationData = 'Generic-WebServer.psd1'

            Credential = 'AdminCredential'
            EnvPrefix = 'test'
        }
    )
}
```
