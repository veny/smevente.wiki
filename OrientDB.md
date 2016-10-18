* [Home Site](http://orientdb.com/)

## Usage

### Import/Export
```sql
> EXPORT DATABASE /tmp/smevente.export
> IMPORT DATABASE /tmp/smevente.export.gz -preserveClusterIDs=TRUE
```

### Prepare for development
```sql
> UPDATE Customer SET phoneNumber='-=NO_SMS=-' WHERE phoneNumber IS NOT NULL AND phoneNumber.length() > 0
> UPDATE Customer SET email='-=NO_MAIL=-' WHERE email IS NOT NULL AND email.length() > 0 AND email <> 'vaclav.sykora@gmail.com'
```

### Login as root into DB
```sql
> CONNECT remote:localhost root rootpwd
```

### change password of a user
```sql
> UPDATE OUser SET password='pwd_as_plain_text' WHERE name='admin'
```