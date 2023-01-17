# Using Windows credentials
`SQLRecon.exe -a Windows -s SQL01 -d master -m whoami`

Expected output:
```
[+] Logged in as:
LAB\jsmith

[+] Mapped to the user:
guest

[+] Roles:
User is a member of public role
User is NOT a member of sysadmin role
```

# Using Local credentials
`SQLRecon.exe -a Local -s SQL02 -d master -u sa -p Password123 -m whoami`

Expected output:
```
[+] Logged in as: 

sa
```

# Using Azure AD credentials
`SQLRecon.exe -a azure -s azure.domain.com -d master -r domain.com -u skawa -p Password123 -m whoami`

Expected output:
```
[+] Logged in as: 

skawa@domain.com
```