Welcome to the tougo-query-builder wiki!

Here is a list of every available command with examples
First you need to initialize the function with "new" so as to get a new empty object
```javascript
var Constructor = require('tougo-query-builder');
var qb = new Constructor;
```
## root function collection
* function **select**   
parameter: string : name of parameters you need to select
* function **from**  
parameter: string : name of table  
* function **innerjoin**  
parameters: string | string | string: first table | second table | column that will be joined
* function **leftjoin**  
parameters: string | string | string: first table | second table | column that will be joined
* function **where**  
parameter: string : where expression (or string command)
* function **insertinto**  
parameters: string | array | array : table name | column names | column values
* function **insertintowithoutputid**  
parameters: string | array | array | string : table name | column names | column values | primary key column name
* function **update**  
parameters: string | array | array : table name | column names | column values
* function **delete**  
* function **groupby**  
* function **union**  
* function **intersect**  
* function **except**  
* function **orderby**  
* function **primarykey**  
* function **getcolumnsanddatatypes**  
* function **in**  
* function **between**  
* function **notbetween**  
* function **take**  
* function **skip**  

## alter function collection
* function **addcolumn**  
* function **removecolumn**  

## string function collection
* function **startswith**  
* function **endswith**  
* function **contains**  

## spatial function collection
* function **GeomFromEWKT**  
* function **GeomFromText**  
* function **AsText**  
* function **Transform**  
* function **Area**  
* function **Length**  


### examples
* SELECT * FROM TABLE
```javascript
var q = qb.select('*').from('table').query;
```
* SELECT * FROM PROPERTY LEFT JOIN TENANT ON PROPERTY.TENANT_ID = TENANT.TENANT_ID
```javascript
var q = qb.select('*').from('property').leftjoin('property','tenant', 'tenant_id').query;
```