#### The configuration file
Erp Studio.net Framework can manage applications divided into different libraries (.dll).
With the `ApplicationModules.config` file we can inform the framework with wich modules our application is made.

```Xml
<?xml version="1.0" encoding="utf-8"?>
  <modules name ="My Erp App" folder="ErpApplication">`
  <module name="Customer" namespace="ERPCustomer"></module>
</modules>
```
This file will be placed in the folder that contains the `ERPManager.exe` file