![Domain Model](https://github.com/veny/smevente/blob/master/ooad/domain-model.png?raw=true)

# Unit
### Mandatory
* name: String
* email: String
* options: Hash
 * {"sms":{"gateway":"sms.sluzba.cz","username":"veny","password":"XXX"}}

### Optional
* type: Enum of [PATIENT, CUSTOMER], null == PATIENT