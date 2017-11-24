# Introduction
This document describes Relay XMPP protocol version 0.
All the requests are made over the HTTP/1.1 protocol, utilising request's URL for passing certain parameters. Request types are listed below.

# Account management

## Registration and authentication

### Registration

    POST /v0/account/register HTTP/1.1
    Content-Type: application/json
    
    {
        "login": "<login name>",
        "password": "<password>"
    }

#### Possible responses

In case of successful registration:

    HTTP/1.1 204 No Content

In case of error:
    
    HTTP/1.1 400 Bad Request
    Content-Type: application/json
    
    {
        "code": <integer code>,
        "reason": "reason description"
    }

Possible errors:

| *Error code* | *Description*                 |
|:-------------|:------------------------------|
| 1            | Account name is already taken |
| 2            | Password is too short (must be 8 characters at least) |

### Authentication

    POST /v0/account/auth HTTP/1.1
    Content-Type: application/json
    
    {
        "login": "<login name>",
        "password": "<password>"
    }


#### Possible responses

In case of successful logging in:

    HTTP/1.1 204 No Content
    Cookie: token=<token value>
    
In case of failed login attempt:

    HTTP/1.1 400 Bad Request
    Content-Type: application/json
    
    {
        "code": <integer code>,
        "reason": "reason description"
    }

Error codes:

| *Error code* | *Description*                 |
|:-------------|:------------------------------|
| 1            | Account does not exist        |
| 2            | Wrong password                |


### Password update

    POST /v0/account/auth HTTP/1.1
    Content-Type: application/json
    
    {
        "oldPassword": "<password>",
        "password": "<password>"
    }


#### Possible responses

In case of successful logging in:

    HTTP/1.1 204 No Content
    
In case of failed login attempt:

    HTTP/1.1 400 Bad Request
    Content-Type: application/json
    
    {
        "code": <integer code>,
        "reason": "reason description"
    }

Error codes:

| *Error code* | *Description*                 |
|:-------------|:------------------------------|
| 1            | Wrong old password            |
| 2            | New password is too short     |

