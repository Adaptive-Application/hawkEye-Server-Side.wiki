Welcome to the hawkEye-Server-Side wiki!
# Hawkeye News API Guide
## Signup Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/signup/api

### Body:
      {
            "username": "someUserName",<-------unique-------->
            "first_name": "SomeFirstName",
            "last_name": "SomeLastName",
            "email":"some.email@id",<-------unique-------->
            "password": "somePasswordOf8DigitMinimum"<-------min 8 digit long password-------->
        }

### Header: 
None

### Response: 
same as Body

## Signin Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/signin/api

### Body:
       {
            "username": "someUserName",
            "password": "somePasswordOf8DigitMinimum"
        }

### Header: 
None

### Response: 
{"status":"Authorized", "token": <##################312323sometoken12213###################>}

## User Preference create Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/preference/create/preference/api

### Body: 
Refer tags.json file

### Header:
 Key="Authorization" value="Token <###############some token recieved when logged in#################>"

### Response: 
key:"status"  value="preference created"

## User Preference update Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/preference/update/preference/api

### Body: 
Refer tags.json file

### Header: 
Key="Authorization" value="Token <###############some token recieved when logged in#################>"

### Response: 
key:"status"  value="preference updated"

## User SubPreference create Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/preference/create/subpreference/api

### Body: 
Refer tags.json file

### Header:
 Key="Authorization" value="Token <###############some token recieved when logged in#################>"

### Response: 
key:"status"  value="subpreference create"

## User SubPreference update Api

### Method: 
Post

### URL: 
http://<some.ip.address>:port/preference/update/subpreference/api

### Body: 
Refer subtags.json file

### Header:
 Key="Authorization" value="Token <###############some token recieved when logged in#################>"

### Response: 
key:"status"  value="subpreference updated"

## Trending News Fetch Api

### Method: 
Get

### URL: 
http://<some.ip.address>:port/trendingnews/api

### Body: 
None

### Header: 
Key="Authorization" value="Token <###############some token recieved when logged in#################>"

### Response: 
refer trendingNewsApiResponse.json






