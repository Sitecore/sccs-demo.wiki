The following provides details on how to install and configure the demo

## Requirements
+ Sitecore Experience Platform 8.0 rev.150223 (8.0 Update-2) -  [link](https://dev.sitecore.net/Downloads/Sitecore_Experience_Platform/8_0/Sitecore_Experience_Platform_8_update2.aspx)
+ Sitecore Commerce 8 powered by Commerce Server 8.0.225.0 (8.0 Update-1) - [link](https://dev.sitecore.net/Downloads/Sitecore_Commerce_powered_by_Commerce_Server/8,-d-,0/Sitecore_Commerce_8_powered_by_Commerce_Server__Update_1.aspx)
  + CommerceServer 11.2.189.0
  + Sitecore Commerce Connect 8.0 rev. 150105
  + Sitecore Commerce Server Connect 8.0 rev. 8.0.225.0
  + Sitecore Merchandising Manager 8.0 rev. 8.0.225.0

## Installation Steps
1.  Install and configure Commerce Server, including web services
2.  From the [Catalog](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Catalog) folder, import _Catalog.xml_ and _Invventory.xml_ using the Commerce Server Catalog Manager. Make sure to Import Schema channges when prompted
3.  From the [Orders](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Orders) folder, execute both files on the Commerce Server _transactionsconfig_ database
4. From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, execute _AdjustSchema.sql_ on the Commerce Server _profiles_ database
5.  From the [Profiles](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Profiles) folder, import _Schema.xml_ using the Commerce Server Manager tool
6. Install Sitecore Experience Platform
7. Install Sitecore Commerce Connect
8. Install Sitecore Commerce Server Connect  
9. Once Sitecore Commerce Server Connect is installed, some changes need to be made to the site's _Web.config_. The snippets required are located in:

```
C:\<wwwroot>\<sitecore-instance>\Website\MergeFiles\Merge.CommerceServer.config
```

To help with the merge, there is a command-line tool located in the [Tools](https://github.com/Sitecore/sccs-demo/tree/master/CS/Database/Tools) folder. This needs to be run at the command-prompt with the following syntax:

```
CSSiteCoreWebConfigMerger.exe inputfile="C:\<wwwroot>\<sitecore-instance>\Website\MergeFiles\Merge.CommerceServer.config" destinationfile="C:\<wwwroot>\<sitecore-instance>\Website\web.config"
```
10. After the merge, ensure the Sitecore web.config contains the correct Commerce Server _sitename_:

```xml
<CommerceServer>
<application siteName="YourCommerceSitename" debugLevel="Production" />
...
```
This would have been configured when Commerce Server was installed in Step 1.

Republish the entire site
Rebuild the follwing indexes: *sitecore_master_index*, *sitecore_web_index*, *commerce_products_master_index*


The following has been added as serialization configuration:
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
