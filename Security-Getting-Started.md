## Introduction

Dgraph supports authentication and authorization directly in the database through the support of JSON Web Tokens (JWT). It works by allowing you to annotate your schema with the different roles a user must claim when executing mutations or queries against specific nodes of data in the database. The administration of users and tokens is left up to you. What Dgraph will do is accept a JWT from the HTTP request, parse the token with a public key you provide, check if the token is valid and not expired (authentication), then validate the roles in the token with the roles defined in the schema (authorization).

To begin with applying authenication and authorization to Dgraph, a user system must exist where you can generate user tokens with proper claims. There are systems out there like Google and Github that can get you started. For this project we wanted to provide you with the basic code for a user system and token generation. This is what the `Travel-Auth` application provides.

## Adding Users

