Through the Package Manager Console install the MetroModernUI framework in our solution
```
Install-Package MetroModernUI -Version 1.4.0
```
Then include the ERPFramework and MetroFramework.extender dlls from the release folder via the AddReference

We create a new form through visual studio.

```c#
public partial class customerForm : Form
{
    public customerForm()
    {
        InitializeComponent();
    }
}
```
![customerForm](http://i65.tinypic.com/jb1niv.jpg)


We change the derivation from form to DocumentForm
```c#
public partial class customerForm : ERPFramework.Forms.DocumentForm
{
    public customerForm()
    {
        InitializeComponent();
    }
}
```
![customerDocumentForm](http://i64.tinypic.com/jzwfb5.jpg)

