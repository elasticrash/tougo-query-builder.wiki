### examples
* SELECT * FROM TABLE
```javascript
var q = qb.select('*').from('table').query;
```
* SELECT * FROM PROPERTY LEFT JOIN TENANT ON PROPERTY.TENANT_ID = TENANT.TENANT_ID
```javascript
var q = qb.select('*').from('property').leftjoin('property','tenant', 'tenant_id').query;
```