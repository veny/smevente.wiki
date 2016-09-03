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