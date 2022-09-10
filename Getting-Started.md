## TeamFiltration 

TeamFiltration is a cross-platform framework for enumerating, spraying, exfiltrating, and backdooring O365 AAD accounts. TeamFiltration, much like CrackMapExec, creates and maintains an on-disk database with information to keep track of past and ongoing operations. The database is built using [LiteDB](https://www.litedb.org/) and can be browsed manually on-disk using their open source [LiteDB Studio](https://github.com/mbdavid/LiteDB.Studio) Windows tool.

Information such as valid user accounts, previously attempted username and password combinations, valid username and password combinations, retrieved access tokens, and much more. This information is kept not only for later access and an easier reporting process, but also to avoid account lockouts and unnecessary login attempts.

![bilde](https://user-images.githubusercontent.com/23613997/189503247-90fe9fce-8bcb-48c4-bccf-6cb25965db9f.png)

This also creates a typical usage flow, much in line with how password spraying attacks are usually performed. Starting with enumeration (OSINT), moving on to user validation, password spraying, and ending with post-exploitation activities such as data exfiltration. 

![Picture1](https://user-images.githubusercontent.com/23613997/189503636-f849621d-9c42-4178-96e3-651c32263ca3.png)



## Quick Start Guide
In order to use the enumeration and spraying module within TeamFiltration , you will need to provide a json config file. **The exfiltration module can be used standalone without said config file**. This configuration file contains information such as PushoverAPI keys, Dehashed API keys, Fireprox endpoints URL and much more. Please see the [guide further down](https://github.com/Flangvik/TeamFiltration#TeamFiltration-Configuration) on how to create your own config.
