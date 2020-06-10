## Introduction

The project has a `private.pem` and `public.pem` file to allow the project to work out of the box with security. Please don't use these keys for your production system. The project has support for generating new private and public key files.

The project also has a bare minimum user system for creating users and generating JSON Web Tokens (JWTs). This document will walk you through the entire process of apply authentication and authorization to the project. All the support for security will be found in the `Travel-Data` and `Travel-Auth` applications.

## Schema

The schema for the user system is defined inside of `schema_graphql.go` located from with the `internal/data` package. This is the important part of the schema related to security.

```
var _document = `enum Role {
	ADMIN
	EMAIL
	MUTATE
	QUERY
}

type User @auth(
    query: { rule: "{$ROLE: { eq: \"ADMIN\" } }" },
    add: { rule: "{$ROLE: { eq: \"ADMIN\" } }" },
    update: { rule: "{$ROLE: { eq: \"ADMIN\" } }" },
    delete: { rule: "{$ROLE: { eq: \"ADMIN\" } }" },
){
    id: ID!
    email: String! @search(by: [exact])
    name: String!
    role: Role!
    password_hash: String!
    date_created: DateTime!
    date_updated: DateTime!
}

. . .

# Dgraph.Authorization X-Travel-Auth Auth RS256 "{{.PublicKey}}"
```

All CRUD operation taken against the `User` node require `ADMIN` privledges or the operations will fail. It's important that a JWT with the `ADMIN` role is provided on any GraphQL call touching the `User` node. Dgraph needs the public key compliment to the private key that is used to generate JWT's so Dgraph can decode and parse claims.

This is the public key currently in use and is a duplicate to what can be found in the `public.pem` file at the root of the project.

```
var _publicKey = `-----BEGIN RSA PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAnZ/BW/tuLr0uxZFw1Q5m
P1JpIksU46o+kIaqIXZjSAduma18m+oSgd1L19Fs9otAjfAlkyU8HF1hJNj/PVv8
MY72vhIWv60xBB4caXuLmflAiJEtvxHfw3WtVR9npQqEowcwrsf7MSSfdHwM4S+F
bMmcl/mE9c7DUrYJBUgu1IbdI7vrEoPE65GFafjZQHkPLUX8OaRXOt4rkT6HfYv+
XqaCs6Ie+dt6xL5HiQpO90/89CAJhi2q8AXvhfxqCVVfLxxd3jNJVq2olkCOLJRE
uJ29Bb460yKOAiDigEUobUpmvT6ggUZNrX71yP0GZxQFBhq9j1IRgPVg4CDA0Pw5
FQIDAQAB
-----END RSA PUBLIC KEY-----`
```

This variable is defined in `schema_graphql.go` for convenience and is injected into the schema using support from the Go templating package.

This is a JWT that provides the `ADMIN` role and was generated using the private key associated with the project in the `private.pem` file.

```
var AdminJWT = `eyJhbGciOiJSUzI1NiIsImtpZCI6IjU0YmIyMTY1LTcxZTEtNDFhNi1hZjNlLTdkYTRhMGUxZTJjMSIsInR5cCI6IkpXVCJ9.eyJBdXRoIjp7IlJPTEUiOiJBRE1JTiJ9LCJleHAiOjE2MjMzNDI3MTQsImlhdCI6MTU5MTgwNjcxNCwiaXNzIjoidHJhdmVsIHByb2plY3QiLCJzdWIiOiIweDUifQ.dxZsiE9WSXBHB-WenJlSK6zqgXs7ykKpQM3BfrTd_WYvfjIo26FhlPxN-Fr_3dR5-U4aMAw61dTNxMMBNPbD4qs8-CnJ0xfSOl8Xa5Y3p-aKpYvTPL_rPZdjcfqTua2t_sOPmZ3d8_VWkKWmdK-42ab751tmXOCrM6kYXoS1_APQwXKfE_q5eBUlTfrIBR29vtrBfWnpN54wR4i-Uk6DalMOduUmUNuZnYGP9ocIU4Ao1RQ8TsZjo6iIsLGM3r86KYypBWsiRAZPMIZjoZAxqhjRBEOaqNUpq6X3vdhQcRYLgh_36_R1QPlhofAaNKrTMvcZNHkBrBsjOB5pwf6IMQ`
```

This variable is defined in `schema_graphql.go` for convenience and is used by the `Travel-Data` tooling to manage users.

## Generating Keys

Generating a set of public and private keys is the first thing you will want to do unless you plan to use the keys provided by the project.

**Make sure the database is up and running by either using the `make up-compose` or `make up-local` commands.**

To generate your own set of private and public key files, use the `keygen` command.

```
$ cd $HOME/code/travel/cmd/travel-auth
$ go run main.go keygen

OUTPUT:
private and public key files generated
```

The result of running this command should be two new files in the current directory. Keep the `private.pem` file secure and out of reach to anyone who should not have it.

For production systems, you **DO NOT** want to store the private key with the project._

## Starting The Database And Creating The Schema

You must have the database started and the schema created before you can execute any user management functions. If you decided to change out the private and public key, you will need to update the information inside the `schema_graphql.go` file including a new token with ADMIN privledges. For now, use the project's keys and token until you learn more.

To start the database and create the schema only run these commands in a fresh terminal.

_When the Google MAP key is missing from the configuration, the `Travel-Data` tooling only creates the schema._

```
$ cd $HOME/code/travel
$ make up-local
$ make seed

OUTPUT:
DATA : 2020/06/10 14:48:31.334895 feed.go:48: feed: Work: Wait for the database is ready ...
DATA : 2020/06/10 14:48:42.752629 main.go:135: main: Missing map key, creating schema only
DATA : 2020/06/10 14:48:42.752647 main.go:136: main: Completed
```

## Adding Users

Adding a user requires four piece of information: username, email, password, role. The current roles that will be used with the application are: ADMIN, MUTATE, QUERY.

```
$ cd $HOME/code/travel/cmd/travel-auth
$ go run main.go adduser bill bill@ardanlabs.com gopher ADMIN

OUTPUT:
user id: 0x03
```

## Generating JWT

Generating a JWT requires a user to already exist in the database. This requires three pieces of information: user-email, private-key-file, algorithm. The algorithm choices are: RS256 or HA256. I recommend using RS256.

```
$ cd $HOME/code/travel/cmd/travel-auth
$ go run main.go gentoken bill@ardanlabs.com ../../private.pem RS256

OUTPUT:
-----BEGIN TOKEN-----
eyJhbGciOiJSUzI1NiIsImtpZCI6IjU0YmIyMTY1LTcxZTEtNDFhNi1hZjNlLTd
kYTRhMGUxZTJjMSIsInR5cCI6IkpXVCJ9.eyJBdXRoIjp7IlJPTEUiOiJBRE1JT
iJ9LCJleHAiOjE2MjMzNTExNDYsImlhdCI6MTU5MTgxNTE0NiwiaXNzIjoidHJh
dmVsIHByb2plY3QiLCJzdWIiOiIweDMifQ.S3mQTRaMyurMurck9SqaVjJlH794
aY-aZnGZEf_CEFvytl21EzVITVWGltrcfPh_t773yWwjAx04-qZOFQuj5OIJ65r
Xoi3aVfDybXCbSOiXSw60n8knc1PBe-dYv90ayWTPRUMQ5No2jxZ5jBTxYfB20L
mmHZ0PTWN53LfzSNoMz1QCXscbugO_Hp4Cw4aeFl2dpYPDdNjOt1fj7DlOKA2II
_puFbGSluHUEisKq4K5Dc9JwQmYmXESPQt2ep-tyPmbqlqEP-NouHaDYhKrTpIX
uNAYphWjhY-7s4APHdspaFAkiBylICe5SqQY91MPk_4BQg6jsqIIkxxWGH6MCw
-----BEGIN TOKEN-----
```

To check if the JWT is valid, go to the [JWT Website](https://jwt.io/) and copy/paste the token in the debugger.