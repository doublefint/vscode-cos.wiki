Full syntax example 
```
Query ListEmployees(City As %String = "") As %SQLQuery 
(ROWSPEC="ID:%Integer,Name:%String,Title:%String", CONTAINID = 1) 
[SqlProc, SqlName=MyProcedureName] 
{
SELECT ID,Name,Title FROM Employee
 WHERE ( Home_City %STARTSWITH :City )
 ORDER BY Name
}
```
