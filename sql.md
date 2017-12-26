#### using temperate table to do the select.
```sql
select A.key1, A.key2, t2.key1 from A left join (select * from B where key='key') t2 on A.key1=t2.key1;
```