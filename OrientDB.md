* [Home Site](http://orientdb.com/)

## Usage

### Import/Export
```
> EXPORT DATABASE /tmp/smevente.export
> IMPORT DATABASE /tmp/smevente.export.gz -preserveClusterIDs=TRUE
```

### Prepare for development
```
> update customer set phoneNumber='123123123'
```

### Login as root into DB
```
> CONNECT remote:localhost root rootpwd
```

### change password of a user
```
> 
```