**Synopsis**
Easy Deployment tool for IBM Storage Spectrum Protect Suite and Cristie Software.

**DESCRIPTION**
       This script will help you to easy deploy IBM Spectrum Protect Clients such

       * Backup-Archive Client
       * Data Protection for Microsoft Exchange
       * Data Protection for Microsoft SQL Server

       And also Cristie Software Product

       * Cristie TBMR

**CONFIGURATION**
       For configure the default values go though the settings.json file with a standard text editor such Notepad.
       Change each value that fits you such following lines where you can change isp.corp.com to your ISP Server Address.
        "IspServerSettings" : [
         {
            "tcpServerAddress" : "isp.corp.com",
            "tcpPort" : "1500",
            "sslEncryption" : "No",
            "sslPort" : "1543"
         },

       And for Nodename you can change section if you want to use Default hostname, do you want to add a suffix to your nodename,
       Do you want to generate a password or sett it on your own. And you can also add the suffix for Exchange nodes and SQL nodes.

       "NodeSettings" : [
        {
            "useOnlyHostname" : "No",
            "nodeExtension" : "-DOMAIN",
            "extensionBeforeAfter" : "After",
            "generatePassword" : "Yes",
            "staticPassword" : "Passw0rdCl3rT3xt"
        },
        {
            "exchExtension" : "_EXC",
            "sqlExtension" : "_SQL"
        }

**EXAMPLE**
       ispinstall.ps1 auto

       Will try automatic to find out if any client is installed and can be upgraded, or do a fresh install and
       automatic install and configure Backup-Archive Client, Data Protection for SQL Server, Data Protection for Exchange
       and Cristie TBMR.

**EXAMPLE**
       ispinstall.ps1 Only-File

       Will only install the IBM Spectrum Protect Backup-Archive Client for you.

**EXAMPLE**
       ispinstall.ps1 Only-Exchange

       Will only install the IBM Spectrum Protect Data Protection for Exchange

**NOTES**
       Written by Christian Petersson
       I take no responsibility for any issues caused by this script.

**FUNCTIONALITY**
       Automatic Install IBM Spectrum Protect Client, DP for SQL, DP for Exchange and Cristie TBMR.

**LINK**
       https://www.cristie.se
