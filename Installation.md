The following provides details on how to install and configure the demo

## Requirements

+ Sitecore Experience Platform 8.0 rev.150427 (8.0 Update-3) -  [link](https://dev.sitecore.net/Downloads/Sitecore_Experience_Platform/8_0/Sitecore_Experience_Platform_80_Update3.aspx)
+ Sitecore Commerce 8 powered by Commerce Server 8.0.225.0 - [link](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_powered_by_Commerce_Server_8.aspx)
+ The specific Commerce-related version numbers required are as follows:
  + CommerceServer 11.2.175.0
  + Sitecore Commerce Connect 8.0 rev. 150105
  + Sitecore Commerce Server Connect 8.0 rev. 8.0.211.0
  + Sitecore Merchandising Manager 8.0 rev. 8.0.216.0
  + Sitecore Reference Storefront 8.0.122.0 (v1.0) [link](https://github.com/Sitecore/Reference-Storefront/releases/tag/8.0.122.0)
+ MongoDB Database 2.6.x - [link](https://www.mongodb.org/downloads#previous)

## Prerequisite Steps

* Install and configure the Sitecore instance, including MongoDB

* Install and configure Sitecore Commerce pb Commerce Server

  - For details on installing and configuring Commerce Server, consult the __Sitecore Commerce Deployment guide__ located [here](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_8_powered_by_Commerce_Server__Update_1.aspx)
  
* Install and configure the Reference Storefront (v1.0 only)

  - For details on installing and configuring the Reference Storefront, consult the __Sitecore Commerce Deployment guide__ located [here](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_8_powered_by_Commerce_Server__Update_1.aspx)

* From the [Catalog](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Catalog) folder, import _Catalog.xml_ and _Inventory.xml_ using the Commerce Server Catalog Manager. Make sure to Import Schema changes when prompted

## Demo Installation with Sitecore Package

* Once the previous steps are completed and you can confirm that the Reference Storefront loads and functions correctly, proceed with the installation of the demo package

* Complete the following 2 steps again, using the files indicated:

  - From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, execute _AdjustSchema.sql_ on the Commerce Server _profiles_ database

  - From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, import _Schema.xml_ using the Commerce Server Manager tool. Access the Commerce Server Manager from the Start Menu

* If you'd like to use the discount/promotions scenarios created for the demo, use [MarketingData.xml](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Marketing) and import using the command line tool located [here](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Tools)
 
* Using the Sitecore Installation Wizard, install _CS.Demo.Package-V1.2.zip_. This file is located in the Releases [section](https://github.com/Sitecore/sccs-demo/releases)

* Once the Installation Wizard completes, ensure the Sitecore _Web.config_ contains the correct Commerce Server _sitename_. This _sitename_ would be the name you chose when running the PuP tool at the start:

```xml
<CommerceServer>
<application siteName="YourCommerceSitename" debugLevel="Production" />
...
```

* Also ensure the Sitecore _Web.config_ contains the right path to the profile encryption keys stored in the registry. This would have been done as part of the Commerce Server installation

* Do a full republish of the entire site.

* Rebuild the follwing indexes: *sitecore_master_index*, *sitecore_web_index*, *commerce_products_master_index*

##  Demo Source

* Ensure that you've installed the package from the previous section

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

* Use Visual Studio's Web Publish functionality to deploy the necessary files to the Sitecore instance on disk

* To streamline the install process of this code, item serialization has been removed from the solution. All Sitecore items required for the demo to work have been included in the Installation Package installed above