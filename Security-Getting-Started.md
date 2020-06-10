## Introduction

Dgraph supports authentication and authorization directly in the database through the support of JSON Web Tokens (JWT). It works by allowing you to annotate your schema with the different roles a user must claim when executing mutations or queries against specific nodes of data in the database. The administration of users and tokens is left up to you. What Dgraph will do is accept a JWT from the HTTP request, parse the token with a public key you provide, check if the token is valid and not expired (authentication), then validate the roles in the token with the roles defined in the schema (authorization).

To begin with applying authenication and authorization to Dgraph, a user system must exist where you can generate user tokens with proper claims. There are systems out there like Google and Github that can get you started. For this project we wanted to provide you with the basic code for a user system and token generation. This is what the `Travel-Auth` application provides.

## JSON Web Tokens

The [JWT](https://jwt.io/) are an open, industry standard RFC 7519 method for representing claims securely between two parties. This is a JWT token that was generated for a user using the `private.pem` file associated with the project.

```
eyJhbGciOiJSUzI1NiIsImtpZCI6IjU0YmIyMTY1LTcxZTEtNDFhNi1hZjNlLTdkYTRhMGUxZTJjMSIsInR5cCI6IkpXVCJ9.
eyJBdXRoIjp7IlJPTEUiOiJBRE1JTiJ9LCJleHAiOjE2MjMzNDI3MTQsImlhdCI6MTU5MTgwNjcxNCwiaXNzIjoidHJhdmVsI
HByb2plY3QiLCJzdWIiOiIweDUifQ.dxZsiE9WSXBHB-WenJlSK6zqgXs7ykKpQM3BfrTd_WYvfjIo26FhlPxN-Fr_3dR5-U4
aMAw61dTNxMMBNPbD4qs8-CnJ0xfSOl8Xa5Y3p-aKpYvTPL_rPZdjcfqTua2t_sOPmZ3d8_VWkKWmdK-42ab751tmXOCrM6kY
XoS1_APQwXKfE_q5eBUlTfrIBR29vtrBfWnpN54wR4i-Uk6DalMOduUmUNuZnYGP9ocIU4Ao1RQ8TsZjo6iIsLGM3r86KYypB
WsiRAZPMIZjoZAxqhjRBEOaqNUpq6X3vdhQcRYLgh_36_R1QPlhofAaNKrTMvcZNHkBrBsjOB5pwf6IMQ
```

If you copy that token into the [JWT debugger](https://jwt.io/) you will see it represents three pieces of information.

**Header**
```
eyJhbGciOiJSUzI1NiIsImtpZCI6IjU0YmIyMTY1LTcxZTEtNDFhNi1hZjNlLTdkYTRhMGUxZTJjMSIsInR5cCI6IkpXVCJ9.

{
  "alg": "RS256",
  "kid": "54bb2165-71e1-41a6-af3e-7da4a0e1e2c1",
  "typ": "JWT"
}
```
* alg (algorithm): The algorithm used to generate the token.
* kid (key id): A unique identifier for looking up the public key from a key store.
* typ (type): The type of token.

**Payload**
```
eyJBdXRoIjp7IlJPTEUiOiJBRE1JTiJ9LCJleHAiOjE2MjMzNDI3MTQsImlhdCI6MTU5MTgwNjcxNCwiaXNzIjoidHJhdmVsI

{
  "Auth": {
    "ROLE": "ADMIN"
  },
  "exp": 1623342714,
  "iat": 1591806714,
  "iss": "travel project",
  "sub": "0x5"
}
```

* roles: The authorizations the user of the token has. 
* iss (issuer): Issuer of the token.
* sub (subject): User of the token.
* exp (expiration time): Time after which the token expires.
* iat (issued at time): Time at which the token was issued; can be used to determine age of the token.

**Verifying Signature**
```
HByb2plY3QiLCJzdWIiOiIweDUifQ.dxZsiE9WSXBHB-WenJlSK6zqgXs7ykKpQM3BfrTd_WYvfjIo26FhlPxN-Fr_3dR5-U4
aMAw61dTNxMMBNPbD4qs8-CnJ0xfSOl8Xa5Y3p-aKpYvTPL_rPZdjcfqTua2t_sOPmZ3d8_VWkKWmdK-42ab751tmXOCrM6kY
XoS1_APQwXKfE_q5eBUlTfrIBR29vtrBfWnpN54wR4i-Uk6DalMOduUmUNuZnYGP9ocIU4Ao1RQ8TsZjo6iIsLGM3r86KYypB
WsiRAZPMIZjoZAxqhjRBEOaqNUpq6X3vdhQcRYLgh_36_R1QPlhofAaNKrTMvcZNHkBrBsjOB5pwf6IMQ

RSASHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
}
```

## Next Steps

Navigate to the [Security Steps](https://github.com/dgraph-io/travel/wiki/security-steps) page to walk through the process of applying authentication and authorization to the project. 

