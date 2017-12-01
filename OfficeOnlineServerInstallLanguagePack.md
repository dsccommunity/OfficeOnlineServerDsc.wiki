**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Key | String | Set to 'present' to specificy that the Language Pack should be installed. | Present, Absent|
| **BinaryDir** | Required | String | Path to folder that contains the setup.exe. you will need to extract wacserverlanguagepack.exe using the /extract switch first. | |
| **Language** | Required | String | Acronym of the locale contained in the specified Language Pack | |

**Description**

The OfficeOnlineServerInstallLanguage DSC resource is used to manage the installation
of the various Language Packs for Office Web Apps 2013 or Office Online
Server 2016. 

Currently the only supported scenario is installation of the binaries, this
resource doesn't allow them to be uninstalled.

**Examples**


***Example 1***

This example shows how to install the French Language Pack to the local server.


    Configuration Example 
    {
        param()

        Import-DscResource -ModuleName OfficeOnlineServerDsc

        OfficeOnlineServerInstallLanguagePack CurrentLanguagePack
        {
            Ensure = "Present"
            BinaryDir = "D:\"
            Language = "fr-fr"
        }
    }


