Please find following steps to create custom table in Magento 2
1. Create di.xml to add the setup resource for your custom table
app/code/CD/Hello/etc/di.xml



> <?xml version="1.0"?>
> <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="../../../../../lib/internal/Magento/Framework/ObjectManager/etc/config.xsd">
>     <type name="Magento\Framework\Module\Updater\SetupFactory">
>         <arguments>
>             <argument name="resourceTypes" xsi:type="array">
>                 <item name="hello_setup" xsi:type="string">Magento\Core\Model\Resource\Setup</item>
>             </argument>
>         </arguments>
>     </type>
> </config>
