In this section we will to learn how create a complete ERP application with
* Customer master
* Item master
* Sale Order

***
#### The configuration file
Erp Studio.net Framework can manage applications divided into different libraries (.dll).
With the `ApplicationModules.config` file we can inform the framework with wich modules our application is made.

```Xml
<?xml version="1.0" encoding="utf-8"?>
  <modules name ="My Erp App" folder="ErpApplication">`
  <module name="ERPCustomer" namespace="ERPCustomer" code="ERPC"></module>
</modules>
```
This file will be placed in the folder that contains the `ERPManager.exe` file

***
#### The module folder
Each module has its own folder with different subfolders as shown.

![Master structure](http://i65.tinypic.com/vy8e2b.jpg)

* **Forms**  
Contains all dataentry of our application
* **ModuleData**  
Contains all class to manage data on database
* **Preferences**  
Contains all preference panels
* **Reports**  
Subdivide in subfolder  
  * **DataSet**  
Contains all dataset used by reports
  * **Forms**  
Contains all forms to manage single report
