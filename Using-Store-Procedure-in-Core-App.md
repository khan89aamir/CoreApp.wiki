## Introduction
The following two operations can be performed in SP.

* Getting details from the Data table and return the data in tabular format.
* Executing DML statements

Both the above operations can contain INPUT and OUTPUT parameters. 

## Methods used in Core APP for Store procedure

**1. SetStoreProcedureData**<br>
**2. ExecuteStoreProcedure_Get** <br>
**3. ExecuteStoreProcedure_DML**<br>
## Core App Store Procedure Training :
### 1. How to set the INPUT/OUPUT parameter value before executing store procedure ?
Providing an INPUT parameter to store procedure :<br><br>
`  ObjCon.SetStoreProcedureData("EMPID", SqlDbType.NVarChar, textBox1.Text);`<br><br>
Note : While providing Input parameter, you dont have to mention the parameter type. By default parameter would be INPUT.

Providing an OUTPUT parameter to store procedure :<br><br>

Store procedure can have multiple output parameter :<br><br>
`ObjCon.SetStoreProcedureData("MaleCount", SqlDbType.Int,null,clsConnection_DAL.ParamType.Output);`<br><br>
**_Note : While providing OUTPUT parameter, you have to mention the parameter type._**

### 2. How to get the data in tabular format using store procedure?

**ExecuteStoreProcedure_Get** <br>

if you want to get the data in Tubular format then you can use this method.<br><br>
`DataTable dtEmployeeData = ObjCon.ExecuteStoreProcedure_Get("SampleDb.[dbo].[spGetEmployeeCountByGender]");`
<br><br>
This method returns DataTable.<br><br>
### 3. How to Perform Insert/Update/Delete Operation in Store Procedure ?

**ExecuteStoreProcedure_DML**<br><br>

If you want to perform Insert/Update/Delete Operation in Store Procedure then you can use this method. <br><br>
This method returns True or False based on the operation result.<br><br>

`bool result=  ObjCon.ExecuteStoreProcedure_DML("SampleDb.[dbo].[spGetEmployeeCountByGender]");` <br><br>

### 4. How to get the data from OUTPUT variable in Store Procedure?<br><br>

you can use **GetOutputParmData** method , this method returns data Table containing all output parameter name and value.<br><br>
**For Example :**
                 `// Setting Input Parameter.`<br>
              `ObjCon.SetStoreProcedureData("Gender", SqlDbType.NVarChar, textBox1.Text);`<br>
                `ObjCon.SetStoreProcedureData("DeptID", SqlDbType.Int, textBox2.Text);`<br><br>
               `// Setting Output Parameter.`<br>
                `ObjCon.SetStoreProcedureData("MaleCount", SqlDbType.Int,null,clsConnection_DAL.ParamType.Output);`<br>
                `ObjCon.SetStoreProcedureData("FemailCount", SqlDbType.Int, null, clsConnection_DAL.ParamType.Output);`<br><br>
               `// Executing the store procedure`<br>
                `DataTable dtEmployee=  ObjCon.ExecuteStoreProcedure_Get("SampleDb.[dbo].[spGetEmployeeCountByGender]");`<br><br>
                `// Fecting the full Output Parameter Values`<br>
                `DataTable dataTable=  ObjCon.GetOutputParmData();`<br>

