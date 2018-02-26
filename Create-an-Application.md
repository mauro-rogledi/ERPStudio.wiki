In this section we will to learn how create a complete ERP application with
* Customer master
* Item master
* Sale Order

***
[](#configurationfile)
#### The configuration file
Erp Studio.net Framework can manage applications divided into different libraries (.dll).
With the `ApplicationModules.config` file we can inform the framework with wich modules our application is made.

```Xml
<?xml version="1.0" encoding="utf-8"?>
  <modules name ="My Erp App" folder="ErpApplication">`
  <module name="ERPCustomer" namespace="ERPApp.Customer" code="ERPC"></module>
</modules>
```


This file will be placed in the folder that contains the `ERPManager.exe` file

***
[](#foldersolution)
#### The folder of solution
![Master structure](http://i65.tinypic.com/vy8e2b.jpg)