## Introduction

The project has a `private.pem` and `public.pem` file to allow the project to work out of the box with security. Please don't use these keys for your production system. The project has support for generating new private and public key files.

The project also has a bare minimum user system for creating users and generating JSON Web Tokens (JWTs). This document will walk you through the entire process of apply authentication and authorization to the project. All the support for security will be found in the `Travel-Auth` application. To run these commands, navigate to the `cmd/travel-auth` folder inside the project. If you follows the general instructions, this should take you there.

```
$ cd $HOME/code/travel/cmd/travel-auth
```

**Everything that follows assumes you have the system up and running using one of the several options outlined under "Running The Project" in the wiki. It also assumes you have set the appropraiate overrides to any default configuration options to access the database.**

## Generating Keys

Generating a set of public and private keys is the first thing you will want to do unless you plan to use the keys provided by the project. Those key files are called `private.pem` and `public.pem` and can be located at the root of the project.

To generate your own set of private and public key PEM files, use the `keygen` command.

```
go run main.go keygen

OUTPUT:
private and public key files generated
```

The result of running this command should be two new files in the current directory. Keep the `private.pem` file secure and out of reach to anyone who should not have it.

## Adding Users

Adding a user requires four piece of information: username, email, password, role. The current roles that will be used with the application are: ADMIN, MUTATE, QUERY.

```
go run main.go adduser bill bill@ardanlabs.com gopher ADMIN

OUTPUT:
user id: 0x03
```

## Generating JWT

Generating a JWT requires a user to already exist in the database. This requires three pieces of information: user-email, private-key-file, algorithm. The algorithm choices are: RS256 or HA256. I recommend using RS256.

```
go run main.go gentoken bill@ardanlabs.com private.pem RS256

OUTPUT:
-----BEGIN TOKEN-----
eyJhbGciOiJSUzI1NiIsImtpZCI6IjU0YmIyMTY1LTcxZTEtNDFhNi1hZjNlLTdkYTRhMGUxZTJjMSIsIn
R5cCI6IkpXVCJ9.eyJyb2xlcyI6WyJBRE1JTiJdLCJleHAiOjE2MjI5ODg3MzUsImlhdCI6MTU5MTQ1Mjc
zNSwiaXNzIjoidHJhdmVsIHByb2plY3QiLCJzdWIiOiIweDE4In0.KubRyQMwh9l6ux0BOPLqJj8Ag7JBm
j_CmII1ttdEnw7iQEfqWEQH1j39njFyFQvvYiBcob-hptWlN4TXmkDF5mK2gJC0T7srmYYr4jf3YoriGkJ
cWzFLYHFL4usmKLryN65AMFy7xpu16YGrVxDqePh8v7OKyjycmd8eyUoDc0r_KlYBwHB5v6TX-eoSi6Xl4
DsGVDxahY0Mjcctt1km9ebKqyA2_YnjJHU0QwvfJ69c8SY6tt6qG8nYIu0WcLJ3ZnUsp61EwaH06UYw6NU
XWXvbEUngwvcvKVmiKMw3I20QePddiBbitx5UtI0WntNU-S2KYCrp5bKaOqLDE5M86A
-----BEGIN TOKEN-----

## Configuring Dgraph

WAITING ON DGRAPH FOR SUPPORT