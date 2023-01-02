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

# Auth API
<img src="https://github.com/ImLoadingUuU/MOFHSimpleAPI/blob/main/imgs/alert_unstable.png?raw=true" width="400" height="50"></img>

URL : `yourAPIurl.com/vpanel/auth`
## Usage
- uname - Username
- passwd - Password
## What it Returns?
### Success Returns
```json
{
        "message": "Success",
        "authID": "ID",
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
