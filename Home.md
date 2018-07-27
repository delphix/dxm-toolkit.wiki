## Overview
Dxtoolkit for masking is a command line script to manipulate Delphix Masking Engine and it is delivered by Delphix professional services team.
Dxmc script is a single command with parameters and arguments delivered as executable file with libraries. Dxm is written in Python, but no knowledge of Python is required unless you want to extend it.  In fact, no programming experience whatsoever is required to use the Dxtoolkit for masking.

## Working with Dxm

### Configuration
Dxm keep a configuration using SQLLite database and it's creating a configuration file (dxmtoolkit.db) when a first engine is added.
When Dxm is started it will execute an action against Masking engine specified in option (--engine) or against engine configured as default one.
By default a session key is keep inside SQLLite database and it's used for all executions. If session is expired or forced to logout, a new session
will be automatically created.

Configure a masking engine using the following steps:

* add engine and set it as default
```
dxmc engine engine add --engine testeng --ip testeng.foo.com --username delphix_admin --default Y
Password:
Repeat for confirmation:
Engine added to configuration
```

* list all engines from configuration
```
dxmc engine list

Engine name                     IP                              username                        protocol  port   default
==============================  ==============================  ==============================  ========  =====  =======
testeng                         testeng.foo.com                 delphix_admin                   http      8282   Y       

```

* update an existing engine, ex. set as non-default
```
dxmc engine update --engine testeng --default N
Configuration for engine testeng updated in database
```

* update an existing engine, ex. change password. If password is provided it will be set without prompting. If empty string is provided '', dxmc will prompt for a new password
```
dxmc engine update --engine testeng --password newpassword
Configuration for engine testeng updated in database

dxmc engine update --engine testeng --password ''
Please enter a password:
Repeat for confirmation:
Configuration for engine testeng updated in database
```

* logout dxmc session
```
dxmc engine logout --engine testeng
```


### Connecting to Delphix Masking engines

DXM can run an operation on one or all engines configured in configuration database:

* _no engine parameter_ Run command for Delphix Masking Engine marked as default in configuration database
* _--engine name_  Run command for one Delphix Masking Engine specified by _name_
* _--engine all_   Run command for all Delphix Masking Engines defined in configuration database

### Working with an environment

DXM is supporting the following actions on the environment object:

* adding a new environment
```
dxmc environment add --envname "Production App" --appname "test app 2"
Environment Production App added
```

* deleting an existing environment
```
dxmc environment delete --envname "Production App"
Environment Production App deleted
```

* listing environments
```
dxmc environment list

Engine name                     Environment name                Application name
==============================  ==============================  ==============================
testeng                         env test 1                      test app 2
```

### Working with a connector

### Common parameters

* _--version_ Display version
* _--debug_ Enable debug mode
* _--help_ Display help
* _--format_ Format ( [fixed] | csv | json )
