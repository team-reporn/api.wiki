# Users
## Ask for login
### Request

#### URL :
    POST http://api.reporn.remiruc.com/api/login

#### Body :
    {
        "mail": "string",
        "password": "string"
    }

### Response
#### Login successful :
    {
        "email": "string",
        "login": "string"
    }

#### Login refused :
    {
        "error": "Unauthorized"
    }