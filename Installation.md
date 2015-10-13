The following provides details on how to install and configure the demo

## Requirements

+ Sitecore Experience Platform 8.0 rev.150427 (8.0 Update-3) -  [link](https://dev.sitecore.net/Downloads/Sitecore_Experience_Platform/8_0/Sitecore_Experience_Platform_80_Update3.aspx)
+ Sitecore Commerce 8 powered by Commerce Server 8.0.225.0 - [link](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_powered_by_Commerce_Server_8.aspx)
+ The specific Commerce-related version numbers required are as follows:
  + CommerceServer 11.2.175.0
  + Sitecore Commerce Connect 8.0 rev. 150105
  + Sitecore Commerce Server Connect 8.0 rev. 8.0.211.0
  + Sitecore Merchandising Manager 8.0 rev. 8.0.216.0
+ MongoDB Database 2.6.x - [link](https://www.mongodb.org/downloads#previous)

## Installation Steps

* Install and configure Commerce Server, including web services. This means running the PuP Tool to deploy a default Commerce Server site/application. For details on installing and configuring Commerce Server, consult the __Sitecore Commerce Deployment guide__ located [here](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_8_powered_by_Commerce_Server__Update_1.aspx)

* From the [Catalog](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Catalog) folder, import _Catalog.xml_ and _Invventory.xml_ using the Commerce Server Catalog Manager. Make sure to Import Schema channges when prompted

* From the [Orders](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Orders) folder, execute both files on the Commerce Server _transactionsconfig_ database

* From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, execute _AdjustSchema.sql_ on the Commerce Server _profiles_ database

* From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, import _Schema.xml_ using the Commerce Server Manager tool. Access the Commerce Server Manager from the Start Menu

* Install and configure Sitecore Experience Platform, including MongoDB for the Experience Database
  + Details on how to install MongoDB on Windows is located [here](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)

* Install Sitecore Commerce Connect using the _Installation Wizard_ from the Sitecore Desktop 

* Install Sitecore Commerce Server Connect using the _updateinstallationwizard.aspx_ admin page

* Once Sitecore Commerce Server Connect is installed, some changes need to be made to the site's _Web.config_. The snippets required are located in: `C:\<wwwroot>\<sitecore-instance>\Website\MergeFiles\Merge.CommerceServer.config`. To help with the merge, there is a command-line tool located in the [Tools](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Tools) folder. This needs to be run at the command-prompt with the following syntax:
```
CSSiteCoreWebConfigMerger.exe inputfile="C:\<wwwroot>\<sitecore-instance>\Website\MergeFiles\Merge.CommerceServer.config" destinationfile="C:\<wwwroot>\<sitecore-instance>\Website\web.config"
```

* After the merge, ensure the Sitecore _Web.config_ contains the correct Commerce Server _sitename_. This _sitename_ would be the name you chose when running the PuP tool at the start:

```xml
<CommerceServer>
<application siteName="YourCommerceSitename" debugLevel="Production" />
...
```

* **Note**: If after the merge, you receive a web.config error that the size of the config file is too large, you will need to update the max size in the registry:

  - In REGEDIT, navigate to _HKLM \Software\Microsoft\InetStp_
  - Add a new Key named _Configuration_
  - Add a new DWORD for _MaxWebConfigFileSizeInKB_, and set the value in KB (use 300KB)
  - Restart the app pool
  - Details here https://support.microsoft.com/en-us/kb/954864

* **Note**: If an error regarding encryption keys is raised, follow the instructions in the [Deployment Guide](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_8_powered_by_Commerce_Server__Update_1.aspx) for configuring encryption keys for profile system data (section 8.3)

* Open the Content Editor and make sure the _Sitecore Commerce_ node is visible in the content tree and that you can view the products in the catalog If the catalog is not displayed, select the catalog on the _Catalogs_ item. Collapse and re-open the parent node to refresh the tree

* Open the following file: `C:\<wwwroot>\<sitecore-instance>\Website\App_Config\Include\Reference.Storefront\Reference.Storefront.config` and ensure the _hostname_ attribute has the correct value based on the instance

* Install the _Adventure Works Images.zip_ file using the installation wizard. This file is found with Reference Storefront download

* Navigate to _http://<your site>/sitecore/admin/UpdateInstallationWizard.aspx_ and install:
    -   Sitecore.Reference.Storefront.Common.8.0.122.0.update
    -   Sitecore.Reference.Storefront.Powered.by.CommerceServer.8.0.122.0.update

* Run _CSSiteCoreWebConfigMerger_ one more time to merge the Reference Storefront configuration changes into the web.config. Use the following syntax on the command-line:

```
CSSiteCoreWebConfigMerger.exe inputfile="C:\<wwwroot>\<sitecore-instance>\Website\MergeFiles\Merge.Commerce.Storefront.config" destinationfile="C:\<wwwroot>\<sitecore-instance>\Website\web.config"
```

* **Note**: If an "invalid sitename" error is raised after this latest merge, simply change your sitename in the web.config

* **Note**: After this merge, remove any extra Profile encryption keys that were added as a result of the merge

* In the Sitecore Content Editor, open `/sitecore/content/Storefront/Home/Product Catalog` and make sure the category datasource is pointing to the correct Departments category in the Commerce Catalog

* Open the Reference Storefront configuration located here: `C:\<wwwroot>\<sitecore-instance>\Website\App_Config\Include\Reference.Storefront\Reference.Storefront.config` and ensure the hostname in the site config matches the hostname for your instance

* Do a full republish the entire site.

* Rebuild the follwing indexes: *sitecore_master_index*, *sitecore_web_index*, *commerce_products_master_index*

* **Note**: If browsing to a catalog or product page throws a null reference exception at this point, make sure the storefront's home node (`/sitecore/content/Storefront/Home`) does not have any invalid/broken links to items in the media library. Verify the _Catalogs_ field for broken links as well

##  Deploying the Demo Source

* Download the source from _Releases_ [here](https://github.com/Sitecore/sccs-demo/releases)

* Extract the solution locally

* Copy _Sitecore.Commerce.Connect.CommerceServer.dll_ and _Sitecore.Commerce.dll_ from the Sitecore instance bin folder to your local solution in the `\demosource\Lib` folder

* Copy all Sitecore dlls from the Sitecore instance bin folder (Sitecore.*.dll) to your local solution in the `\demosource\Lib\Sitecore` folder

* Edit the publish profiles to ensure the publish URL is correct, based on the Sitecore instance hostname. 

```xml
...
<publishUrl>http://csdemo/</publishUrl>
...
```

* Publish profiles are located here:
    - `\CS\CSF\Properties\PublishProfiles\Commerce.Storefront.pubxml`
    - `\Common\CommonSettings\Properties\PublishProfiles\Common.Settings.pubxml`

* Verify that the _site_ node in `\CS\CSF\App_Config\Include\Reference.Storefront\Reference.Storefront.config` has the correct hostname based on your Sitecore instance

* The Sitecore instance needs to be updated with the content items in this solution. Update the serialization config file located here:
    - `\CS\CSF\App_Config\Include\csdemo.serialization.config`

  Ensure that the serialization folder is correct for your local solution:

```xml
...
<settings>
  <setting name="SerializationFolder">
    <patch:attribute name="value">C:\path\to\demo\source\items</patch:attribute>
  </setting>
</settings>
...
```

* If the serialization config changes have been deployed, go to _http://sitecore_instance/sitecore/admin/serialization.aspx_ and select _core_ and _master_ databases and click _Update databases_. This will update Sitecore with the items on disk. If the filesystem needs to be updated with the pre-configured Sitecore Items, use _Serialize Pre-configured_ on the serialization page. This will overwrite any serialized items in the solution on disk.

  The following items have been added as serialization configuration:

```xml
<serialization>
      <default>
        <include database="master" path="/sitecore/Commerce/Countries and Geographical Regions"/>
        <include database="master" path="/sitecore/Commerce/Payment Options"/>
        <include database="master" path="/sitecore/Commerce/Shipping Options"/>
        <include database="master" path="/sitecore/content/Storefront"/>
        <include database="master" path="/sitecore/layout/Layouts"/>
        <include database="master" path="/sitecore/layout/Renderings/Storefront"/>
        <include database="master" path="/sitecore/media library/Images/Storefront"/>
        <include database="master" path="/sitecore/media library/Files/Storefront"/>
        <include database="master" path="/sitecore/system/Marketing Control Panel/Engagement Plans/CommerceConnect"/>
        <include database="master" path="/sitecore/system/Marketing Control Panel/Profiles/Product"/>
        <include database="master" path="/sitecore/templates/Storefront"/>
      </default>
</serialization>
```

* Serialization events have been enabled in the solution and will serialize items that are changed if you require source control for items. Events can be commented out if they are not required. These events are located in the same configuration file.