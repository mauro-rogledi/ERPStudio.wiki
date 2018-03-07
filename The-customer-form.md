We create a new form through visual studio in forms folder of solution.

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

