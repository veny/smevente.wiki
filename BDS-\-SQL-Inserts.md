```sql
INSERT INTO User(username, password, fullname, deleted) VALUES('veny', 'SHA:40bd001563085fc35165329ea1ff5c5ecbdbbeef', 'max mustermann', false)
INSERT INTO User(username, password, fullname, deleted) VALUES('max', 'SHA:40bd001563085fc35165329ea1ff5c5ecbdbbeef', 'max mustermann', false)

INSERT INTO Unit(name, deleted) VALUES('first', false)
INSERT INTO Unit(name, deleted) VALUES('second', false)
INSERT INTO Unit(name, deleted) VALUES('third', false)

INSERT INTO Membership(user, unit, role) VALUES(#8:0, #9:0, 'ADMIN')
INSERT INTO Membership(user, unit, role) VALUES(#8:0, #9:1, 'MEMBER')
INSERT INTO Membership(user, unit, role) VALUES(#8:1, #9:1, 'ADMIN')
INSERT INTO Membership(user, unit, role) VALUES(#8:1, #9:2, 'MEMBER')
```