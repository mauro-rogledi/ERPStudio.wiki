The DBManager is the class used by ERPFramework to find, read and write data to the database.
Each dataentry has its own DBManager.
```c#
internal class DBManagerCustomer : DBManager
{
    public DBManagerCustomer(string name, IDocument document)
        : base(name, document)
    { }

    protected override void dAdapter_MasterRowUpdating(object sender, SqlABRowUpdatingEventArgs e)
    {
        base.dAdapter_MasterRowUpdating(sender, e);
    }

    protected override string CreateMasterQuery(ref List<SqlABParameter> dParam)
    {
        var qB = new QueryBuilder();

        return qB.SelectAllFrom<CustomerTable>().
            Where(CustomerTable.ID).IsEqualTo(dParam[0]).
            Query;
    }

    protected override List<SqlABParameter> CreateMasterParam()
    {
        var PList = new List<SqlABParameter>();

        var sParam1 = new SqlABParameter("@p1", CustomerTable.ID) { Value = CustomerTable.ID.DefaultValue };
        PList.Add(sParam1);
        return PList;
    }

    protected override void SetParameters(ERPFramework.Controls.IRadarParameters key, DBCollection collection)
    {
        collection.Parameter[0].Value = key[0];
    }
}
```