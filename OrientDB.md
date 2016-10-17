* [Home Site](http://orientdb.com/)

## Usage

### Import/Export
```
> EXPORT DATABASE /tmp/smevente.export
> IMPORT DATABASE /tmp/smevente.export.gz -preserveClusterIDs=TRUE
```

### Prepare for development
```sql
> UPDATE Customer SET phoneNumber='123123123'
> UPDATE Customer SET email='-=NO_MAIL=-' WHERE email IS NOT NULL AND email.length() > 0
```

### Login as root into DB
```
> CONNECT remote:localhost root rootpwd
```

### change password of a user
```
> UPDATE OUser SET password='pwd_as_plain_text' WHERE name='admin'
```