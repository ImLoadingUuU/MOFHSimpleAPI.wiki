# Methods
ALL METHODS USE `POST`

# Register API
<img src="https://github.com/ImLoadingUuU/MOFHSimpleAPI/blob/main/imgs/allowed.png?raw=true" width="400" height="50"></img>

URL : `yourAPIurl.com/register`

## Usage

- ResellerDomain - Your Reseller Domain or byethost11.com
- clientDomain - clientDomain + ResellerDomain*
- clientPassword - Client Password*
- clientPlan - Client Plan
- clientEmail - Email*
- code - Verification Code

# Login API
## Usage
- uname
- passwd
# Activate API
<img src="https://github.com/ImLoadingUuU/MOFHSimpleAPI/blob/main/imgs/alert_unstable.png?raw=true" width="400" height="50"></img>

URL : `yourAPIurl.com/vpanel/activate`
## Usage
- uname - Username
- passwd - Password
## What it Returns?
### Success Returns
```json
{
        "message": "Success",
        "authID": "ID",
        "cookie": "Cookie",
        "successful": true
      }
```
### Error Returns`
```json
{
        "message": "Success",
        "successful": false
      }
```

# Login API
<img src="https://github.com/ImLoadingUuU/ProjectSUKA/blob/main/imgs/Info_vP_Login_Required.png?raw=true" width="710" height="160"> </img>

URL: `yourAPIurl.com/vpanel/login`


## Usage

- authID - Register Will Return,Used to Verify
- phpsessid - Register Will Return,Used to Login