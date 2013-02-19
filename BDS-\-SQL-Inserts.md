* passwords: 123

```sql
INSERT INTO User(username, password, fullname, deleted) VALUES('veny', 'SHA:40bd001563085fc35165329ea1ff5c5ecbdbbeef', 'bazz bar', false)
INSERT INTO User(username, password, fullname, deleted) VALUES('max', 'SHA:40bd001563085fc35165329ea1ff5c5ecbdbbeef', 'max mustermann', false)

INSERT INTO Unit(name, description, type, deleted) VALUES('first', 'desc of first', 'PATIENT', false)
INSERT INTO Unit(name, description, type, deleted) VALUES('second', 'desc of second', 'CUSTOMER', false)

INSERT INTO Membership(user, unit, role, significance) VALUES(#8:0, #9:0, 'ADMIN', 10)
INSERT INTO Membership(user, unit, role, significance) VALUES(#8:0, #9:1, 'MEMBER', 20)
INSERT INTO Membership(user, unit, role, significance) VALUES(#8:1, #9:1, 'ADMIN', 40)
INSERT INTO Membership(user, unit, role, significance) VALUES(#8:1, #9:0, 'MEMBER', 30)

INSERT INTO Patient(unit, firstname, surname, asciiFullname, birthNumber, phoneNumber, deleted) VALUES(#9:0, 'Jan', 'Novák', 'JAN NOVAK', '7001012000', '606123123', false)
INSERT INTO Patient(unit, firstname, surname, asciiFullname, birthNumber, phoneNumber, deleted) VALUES(#9:0, 'Petr', 'Žluťoučký', 'PETR ZLUTOUCKY', '7002023000', '606123123', false)
INSERT INTO Patient(unit, firstname, surname, asciiFullname, birthNumber, phoneNumber, deleted) VALUES(#9:1, 'Lída', 'Modrá', 'LIDA MODRA', '7051011000', '606123123', false)

INSERT INTO Procedure(unit, name, messageText, type, color, time) VALUES(#9:0, 'Beleni', 'Prijdte na beleni', 'IN_CALENDAR', 'FF0000', 30)
INSERT INTO Procedure(unit, name, messageText, type, color, time) VALUES(#9:0, 'Extrakce', 'Prijdte na trhani', 'IN_CALENDAR', '00FF00', 60)
INSERT INTO Procedure(unit, name, messageText, type) VALUES(#9:0, 'Dovolena', 'Mame dovolenou', 'IMMEDIATE_MESSAGE')

INSERT INTO Event(author, patient, procedure, text, startTime, length) VALUES(#8:0, #11:0, #12:0, 'Message text', '2012-10-10 10:10:00', 10)
```