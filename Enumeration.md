# Enumerating Active Directory for MSSQL SPNs 
`SQLRecon.exe -e domain`

Expected output:
```
Looking for MSSQL SPNs... 1 found.

ComputerName:  sql-1.testlab.local
Instance:      sql-1.testlab.local:1433
AccountSid:    S-1-5-21-2069981338-4065946598-1978351842-1104
AccountName:   mssql_svc
AccountCn:     MS SQL Service
Service:       MSSQLSvc
SPN:           MSSQLSvc/sql-1.testlab.local:1433
LastLogon:     12/01/0423 14:20:24
```

# Enumerating Active Directory for MSSQL SPNs with FQDN
`SQLRecon.exe -e domain -d testlab.local`

Expected output:
```
Looking for MSSQL SPNs... 1 found.

ComputerName:  sql-1.testlab.local
Instance:      sql-1.testlab.local:1433
AccountSid:    S-1-5-21-2069981338-4065946598-1978351842-1104
AccountName:   mssql_svc
AccountCn:     MS SQL Service
Service:       MSSQLSvc
SPN:           MSSQLSvc/sql-1.testlab.local:1433
LastLogon:     12/01/0423 14:20:24
```