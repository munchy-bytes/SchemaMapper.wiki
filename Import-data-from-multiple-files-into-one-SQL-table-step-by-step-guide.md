In this page, i will describe how to use SchemaMapper to import data from multiple files with different schemas into one SQL table. 

In this example, the files contains the credentials of SQL Server instances saved by many users and the goal is to stored them all inside on table in a SQL database.

<h1>Source files</h1>

**Flat file**

![txt_source](https://user-images.githubusercontent.com/28642880/53767648-19068e80-3edf-11e9-8a17-4108774421df.PNG)

- File extension: .txt
- Columns: server, user, pass
- FilePath: D:\SchemaMapperTest\Password_Test.txt

**Excel file**

![xlsx_source](https://user-images.githubusercontent.com/28642880/53768059-65060300-3ee0-11e9-8923-0a4d5564b7ae.PNG)

- File extension: .xlsx
- Columns: SQL Instance, username, password, AddedBy
- FilePath: D:\SchemaMapperTest\Password_Test.xlsx

**Access database**

![accdb_source](https://user-images.githubusercontent.com/28642880/53767822-9f22d500-3edf-11e9-84b2-dfeb3f8f6926.PNG)

- File extension: .accdb
- Table name: Passwords
- Columns: ID, Server Name, Login, Password, AddedDate
- FilePath: D:\SchemaMapperTest\Password_Test.accdb

<h1>Expected SQL destination table</h1>

- Schema: dbo
- Table name: Passwords
- Columns: 
  - [User_Name] nvarchar(255), [Password] nvarchar(255), [Server_Name] nvarchar(255)
  - [AddedDate] DateTime *(contains current date)*
  - [UserAndPassword] nvarchar(255) *(concatenate user and password using a vertical bar `|`)*

<h1>Initializing SchemaMapper class</h1>

To initialize the SchemaMapper class you should follow these steps:

1. Add `SchemaMapperDLL` as reference and import the `SchemaMapping` and `Converters` namespaces:

```cs
using SchemaMapperDLL.Classes.Converters;
using SchemaMapperDLL.Classes.SchemaMapping;
```

2. Create a `SchemaMapper` class and pass the Destination schema and table names as parameters:

```cs
SchemaMapper smPasswords = new SchemaMapper("dbo","Passwords");
```

3. Define destination Columns within the `SchemaMapper` class:

```cs
//Define Server_Name , User_Name, Password columns
SchemaMapper_Column smServerCol = new SchemaMapper_Column("Server_Name", SchemaMapper_Column.ColumnDataType.Text);
SchemaMapper_Column smUserCol = new SchemaMapper_Column("User_Name", SchemaMapper_Column.ColumnDataType.Text);
SchemaMapper_Column smPassCol = new SchemaMapper_Column("Password", SchemaMapper_Column.ColumnDataType.Text);

//Define AddedDate column and fill it with a fixed value = Date.Now
SchemaMapper_Column smAddedDate = new SchemaMapper_Column("AddedDate", SchemaMapper_Column.ColumnDataType.Date,DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"));
   
//Define UserAndPassword column with and expression = [User_Name] + '|' + [Password]
SchemaMapper_Column smUserPasswordCol = new SchemaMapper_Column("UserAndPassword",SchemaMapper_Column.ColumnDataType.Text,true,"[User_Name] + '|' + [Password]");

//Add columns to SchemaMapper
smPasswords.Columns.Add(smServerCol);
smPasswords.Columns.Add(smUserCol);
smPasswords.Columns.Add(smPassCol);
smPasswords.Columns.Add(smAddedDate);
smPasswords.Columns.Add(smUserPasswordCol);
```

4. Now, you should add all possible inputs for each destination columns

```cs
//Add all possible input Columns Names for each Column
smServerCol.MappedColumns.AddRange(new[] {"server","SQL Instance","Server Name"});
smUserCol.MappedColumns.AddRange(new[] { "username", "user", "Login"});
smPassCol.MappedColumns.AddRange(new[] { "Password","pass", "password" });
```

5. All unwanted columns should be added to the `IgnoredColumns` list

```cs
//Sys_SheetName and Sys_ExtraFields are an auto generated columns while reading Excel file
smPasswords.IgnoredColumns.AddRange(new[] { "ID", "AddedBy", "AddedDate", "Sys_Sheetname", "Sys_ExtraFields"});
```

<h1>Converting files into DataTables with unified schema</h1>

1. Now we should convert files into `DataTable` objects

```cs
//Excel file
DataTable dtExcel;
DataTable dtText;
DataTable dtAccess;

//Excel worksheet
using (SchemaMapperDLL.Classes.Converters.MsExcelImport smExcel = new SchemaMapperDLL.Classes.Converters.MsExcelImport(@"D:\SchemaMapperTest\Password_Test.xlsx"))
{
   //Read Excel
   smExcel.BuildConnectionString();
   var lst = smExcel.GetSheets();
   //Read only from the first worksheet and consider the first row as header
   dtExcel = smExcel.GetTableByName(lst.First(), true, 0);
}

//Flat file
using (SchemaMapperDLL.Classes.Converters.FlatFileImportTools smFlat = new SchemaMapperDLL.Classes.Converters.FlatFileImportTools(@"D:\SchemaMapperTest\Password_Test.txt",true,0))
{

   //Read flat file structure
   smFlat.BuildDataTableStructure();
   //Import data from flat file
   dtText = smFlat.FillDataTable();

}

//Access database

using (SchemaMapperDLL.Classes.Converters.MsAccessImport smAccess = new SchemaMapperDLL.Classes.Converters.MsAccessImport(@"D:\SchemaMapperTest\Password_Test.accdb"))
{

//Build connection string and retrieve Access metadata
smAccess.BuildConnectionString();
smAccess.getSchemaTable();
//Read data from Passwords table 
dtAccess = smAccess.GetTableByName("Passwords");
}
```

2. After reading data from files, we need to change the tables structure to match the destination table structure:

```cs
smPasswords.ChangeTableStructure(ref dtExcel);
smPasswords.ChangeTableStructure(ref dtText);
smPasswords.ChangeTableStructure(ref dtAccess );
```

<h1>Importing to SQL</h1>

1. To create the Destination Table we used the following command:

```cs
string connectionstring = @"Data Source=.\SQLINSTANCE;Initial Catalog=tempdb;integrated security=SSPI;";
smPasswords.CreateDestinationTable(con);
```

2. At the end, we have to insert data into SQL. There are two methods to achieve that:

**Insert using Bulk insert method**

```cs
smPasswords.InsertToSQLUsingSQLBulk(dtExcel, connectionstring);
smPasswords.InsertToSQLUsingSQLBulk(dtText, connectionstring);
smPasswords.InsertToSQLUsingSQLBulk(dtAccess , connectionstring);
```

**Insert using stored procedure with table variable parameter**
```cs
smPasswords.InsertToSQLUsingStoredProcedure(dtExcel, connectionstring);
smPasswords.InsertToSQLUsingStoredProcedure(dtText, connectionstring);
smPasswords.InsertToSQLUsingStoredProcedure(dtAccess , connectionstring);
```

**Result**

![sql result](https://user-images.githubusercontent.com/28642880/53771012-c7afcc80-3ee9-11e9-9c5b-435ca050fce5.PNG)

------------------------------------

<h1>Storing SchemaMapper information into XML</h1>

You can save the `SchemaMapper` class into an XML file using the following method:

```cs
smPasswords.WriteToXml(Environment.CurrentDirectory + "\\SchemaMapper\\1.xml");
```

When you need it you can create a new `SchemaMapper` class based on the XML file: 

```cs
SchemaMapper smPasswords = new SchemaMapper(Environment.CurrentDirectory + "\\SchemaMapper\\1.xml");
```

Or you can load it into an existing `SchemaMapper` class:

```cs
smPassword.ReadFromXML(Environment.CurrentDirectory + "\\SchemaMapper\\1.xml");
```