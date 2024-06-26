
![banner-server-seljaki](https://github.com/Seljaki/wiki/assets/76446384/cade9aca-4dbc-4b35-8b0c-83e6e098a2bc)

# Project: seljaki
# 📁 Collection: auth 


## End-point: login
### Method: POST
>```
>{{SERVER_URL}}/auth/login
>```
### Body (**raw**)

```json
{
    "username": "admin",
    "password": "admin"
}
```

### Response: 200
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwidXNlcm5hbWUiOiJhZG1pbiIsImlhdCI6MTcxNjIwMDM1MSwiZXhwIjoxNzE4NzkyMzUxfQ.F86iSlWki04AUCyyqULZmEgvMomOnzKYVk9YQTUycgA",
    "user": {
        "id": 1,
        "username": "admin",
        "email": null
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: users 


## End-point: new user
### Method: POST
>```
>{{SERVER_URL}}/users
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "username": "abbba2",
    "password": "geslo123"
}
```

### Response: 200
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywidXNlcm5hbWUiOiJhYmJiYSIsImlhdCI6MTcxNTYxOTg3MCwiZXhwIjoxNzE4MjExODcwfQ.SIris_GRR5bTadvYeEMkr3yYPtNVbQ8zeziUxNAI8Fg"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: list users
### Method: GET
>```
>{{SERVER_URL}}/users
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 201
```json
{
    "users": [
        {
            "id": 1,
            "username": "admin",
            "email": null
        },
        {
            "id": 2,
            "username": "abbba",
            "email": "abba@test.com"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update user
### Method: PUT
>```
>{{SERVER_URL}}/users
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "username": "abbba",
    "email": "abba@test.com",
    "password": "geslo123"
}
```

### Response: 200
```json
{
    "user": {
        "id": 1,
        "username": "admin",
        "password": "$2b$10$cmnhypCSxE8OW/P2j9Z.Yuh0HjSiNLCZOIUHxaTM.oCn.bQ.jAmNW",
        "email": "abba@abba.com"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete user
### Method: DELETE
>```
>{{SERVER_URL}}/users/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "message": "Deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: companies 


## End-point: add company all
### Method: POST
>```
>{{SERVER_URL}}/companies
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "PETROL d.d., Ljubljana",
    "address": "Dunajska cesta 50, Ljubljana, 1000 Ljubljana",
    "isTaxpayer": true,
    "accessToken": "SeljakiAwesome",
    "phone": "031245123",
    "taxNumber": "si80267432",
    "iban": "SI56 0292 3002 0267 126",
    "email": "podpora.strankam@petrol.si",
    "isDefaultIssuer": false
}
```

### Response: 200
```json
{
    "company": {
        "id": 4,
        "name": "PETROL d.d., Ljubljana",
        "address": "Dunajska cesta 50, Ljubljana, 1000 Ljubljana",
        "accesstoken": "SeljakiAwesome",
        "istaxpayer": true,
        "phone": "031245123",
        "taxnumber": "si80267432",
        "iban": "SI56 0292 3002 0267 126",
        "email": "podpora.strankam@petrol.si",
        "defaultissuer": false
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: add company minimal
### Method: POST
>```
>{{SERVER_URL}}/companies
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "Test firma 1",
    "address": "Vičava 1, 2273 Ptuj"
}
```

### Response: 200
```json
{
    "company": {
        "id": 5,
        "name": "Test firma 1",
        "address": "Vičava 1, 2273 Ptuj",
        "accesstoken": "c48d957f-ba0d-4665-aaa4-cee67bd4b929",
        "istaxpayer": false,
        "phone": null,
        "taxnumber": null,
        "iban": null,
        "email": null,
        "defaultissuer": false
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: list companies
### Method: GET
>```
>{{SERVER_URL}}/companies
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "username": "abbba",
    "email": "abba@test.com",
    "password": "geslo123"
}
```

### Response: 200
```json
{
    "companies": [
        {
            "id": 1,
            "name": "Test firma 1",
            "address": "Vičava 1, 2273 Ptuj",
            "accesstoken": "378fbb3b-3c44-471b-bff9-7ca64f3f8290",
            "istaxpayer": false,
            "phone": null,
            "taxnumber": null,
            "iban": null,
            "email": null,
            "defaultissuer": false
        },
        {
            "id": 2,
            "name": "Test firma 1",
            "address": "Vičava 1, 2273 Ptuj",
            "accesstoken": "ba419dd8-72e0-4146-92bd-8f273282744d",
            "istaxpayer": false,
            "phone": null,
            "taxnumber": null,
            "iban": null,
            "email": null,
            "defaultissuer": false
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get by name
### Method: GET
>```
>{{SERVER_URL}}/companies?name=test
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "username": "abbba",
    "email": "abba@test.com",
    "password": "geslo123"
}
```

### Query Params

|Param|value|
|---|---|
|name|test|


### Response: 200
```json
{
    "companies": [
        {
            "id": 2,
            "name": "Test firma 3",
            "address": "Vičava 1, 2273 Ptuj",
            "accessToken": "ddd26b6e-83a1-4846-9ad6-db4da6157aac",
            "isTaxpayer": false,
            "phone": "01265213",
            "taxNumber": null,
            "iban": null,
            "email": "testmail@test.com",
            "defaultIssuer": true
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get default issuer
### Method: GET
>```
>{{SERVER_URL}}/companies/defaultIssuer
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "company": {
        "id": 8,
        "name": "test93",
        "address": "test2",
        "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
        "isTaxpayer": true,
        "phone": "090909090",
        "taxNumber": "123456789",
        "iban": "123456789123",
        "email": "testtest",
        "defaultIssuer": true
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get by id
### Method: GET
>```
>{{SERVER_URL}}/companies/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "username": "abbba",
    "email": "abba@test.com",
    "password": "geslo123"
}
```

### Response: 200
```json
{
    "company": {
        "id": 2,
        "name": "Test firma 3",
        "address": "Vičava 1, 2273 Ptuj",
        "accessToken": "ddd26b6e-83a1-4846-9ad6-db4da6157aac",
        "isTaxpayer": false,
        "phone": "01265213",
        "taxNumber": null,
        "iban": null,
        "email": "testmail@test.com",
        "defaultIssuer": true
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update company
### Method: PUT
>```
>{{SERVER_URL}}/companies/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "Test firma 3",
    "email": "testmail@test.com",
    "phone": "01265213",
    "isDefaultIssuer": true
}
```

### Response: 200
```json
{
    "company": {
        "id": 2,
        "name": "Test firma 3",
        "address": "Vičava 1, 2273 Ptuj",
        "accesstoken": "ba419dd8-72e0-4146-92bd-8f273282744d",
        "istaxpayer": false,
        "phone": "01265213",
        "taxnumber": null,
        "iban": null,
        "email": "testmail@test.com",
        "defaultissuer": true
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete company
### Method: DELETE
>```
>{{SERVER_URL}}/companies/5
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "message": "Company deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: equipment 


## End-point: add equipment all
### Method: POST
>```
>{{SERVER_URL}}/equipment
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "please work",
    "nextService": "2025-12-12",
    "nextServiceHours": 200,
    "hours": 10,
    "equipmentType": "TRUCK"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: add equipment minimal
### Method: POST
>```
>{{SERVER_URL}}/equipment
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "i have minimal info yay"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: list equipment
### Method: GET
>```
>{{SERVER_URL}}/equipment
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get equipment by name
### Method: GET
>```
>{{SERVER_URL}}/equipment?name=yay
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Query Params

|Param|value|
|---|---|
|name|yay|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get by id
### Method: GET
>```
>{{SERVER_URL}}/equipment/1
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update equipment by id
### Method: PUT
>```
>{{SERVER_URL}}/equipment/5
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "OK yay mirno",
    "hours": 22
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete equipment
### Method: DELETE
>```
>{{SERVER_URL}}/equipment/1
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: plots 


## End-point: add plot
### Method: POST
>```
>{{SERVER_URL}}/plots
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "Test polje",
    "note": "Lorem ipsum",
    "boundary": {
        "type": "Polygon",
        "crs": {
            "type": "name",
            "properties": {
                "name": "urn:ogc:def:crs:EPSG::4326"
            }
        },
        "coordinates": [
            [
                [
                    16.0657,
                    46.402
                ],
                [
                    16.0658,
                    46.402
                ],
                [
                    16.0659,
                    46.402
                ],
                [
                    16.0657,
                    46.4025
                ],
                [
                    16.0657,
                    46.4024
                ],
                [
                    16.0656,
                    46.4021
                ],
                [
                    16.0656,
                    46.4021
                ],
                [
                    16.0657,
                    46.402
                ]
            ]
        ]
    },
    "plotNumber": "1581",
    "cadastralMunicipality": 329
}
```

### Response: 200
```json
{
    "plot": {
        "id": 4,
        "title": "Test polje",
        "note": "Lorem ipsum",
        "boundary": "0103000020D20E00000100000008000000735DEAAA70C2214180CAE57A41300141502DCA0B80C22141A0240D4F42300141C5FCA96C8FC221418097392343300141F20B992B6FC2214160419311FE310141EAF942786FC221418090A326A5310141819862FD60C2214100D7B29199300141819862FD60C2214100D7B29199300141735DEAAA70C2214180CAE57A41300141",
        "bbox": "BOX(581936.4948928506 140808.18500860408,581959.7122344008 140863.75858164858)",
        "plotSize": 598,
        "plotNumber": "1581",
        "cadastralMunicipality": 329,
        "archived": false
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: add plot crs 3794 (slo)
### Method: POST
>```
>{{SERVER_URL}}/plots
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "Test polje",
    "note": "Lorem ipsum",
    "boundary": {
        "type": "Polygon",
        "crs": {
            "type": "name",
            "properties": {
                "name": "urn:ogc:def:crs:EPSG::3794"
            }
        },
        "coordinates": [
            [
                [
                    581940.98,
                    140807.09
                ],
                [
                    581948.47,
                    140803.95
                ],
                [
                    581959.58,
                    140804.17
                ],
                [
                    581947.42,
                    140859.3
                ],
                [
                    581942.26,
                    140848.36
                ],
                [
                    581934.95,
                    140823.66
                ],
                [
                    581936.02,
                    140813.85
                ],
                [
                    581940.98,
                    140807.09
                ]
            ]
        ]
    },
    "plotNumber": "1581",
    "cadastralMunicipality": 329
}
```

### Response: 200
```json
{
    "plot": {
        "id": 2,
        "title": "Test polje",
        "note": "Lorem ipsum",
        "boundary": "0103000020D20E000001000000080000005C8FC2F569C2214185EB51B8383001410AD7A3F078C221419A9999991F3001418FC2F5288FC22141C3F5285C21300141713D0AD776C2214166666666DA31014152B81E856CC2214114AE47E182310141666666E65DC221417B14AE47BD300141A4703D0A60C22141CDCCCCCC6E3001415C8FC2F569C2214185EB51B838300141",
        "bbox": "BOX(581934.95 140803.95,581959.58 140859.3)",
        "plotSize": 768,
        "plotNumber": "1581",
        "cadastralMunicipality": 329,
        "archived": false
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all plots
### Method: GET
>```
>{{SERVER_URL}}/plots
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "xmin": 581830.2505,
    "ymin": 140899.6491, 
    "xmax": 582036.8292, 
    "ymax": 140999.4818
}
```

### Response: 200
```json
{
    "plots": [
        {
            "id": 1,
            "title": "Test polje",
            "note": "Lorem ipsum",
            "plotSize": 0,
            "plotNumber": "1581",
            "cadastralMunicipality": 329,
            "archived": false
        },
        {
            "id": 2,
            "title": "Test polje",
            "note": "Lorem ipsum",
            "plotSize": 768,
            "plotNumber": "1581",
            "cadastralMunicipality": 329,
            "archived": false
        },
        {
            "id": 3,
            "title": "Test polje",
            "note": "Lorem ipsum",
            "plotSize": 598,
            "plotNumber": "1581",
            "cadastralMunicipality": 329,
            "archived": false
        },
        {
            "id": 4,
            "title": "Test polje",
            "note": "Lorem ipsum",
            "plotSize": 598,
            "plotNumber": "1581",
            "cadastralMunicipality": 329,
            "archived": false
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: geo json get all plots
### Method: GET
>```
>{{SERVER_URL}}/plots/geojson
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "xmin": 581668.3660,
    "ymin": 140604.6697, 
    "xmax": 582321.4782, 
    "ymax": 141060.8991,
    "inputSrid": 3794,
    "outputSrid": 4326
}
```

### Response: 200
```json
{
    "plots": []
}
```

### Response: 200
```json
{
    "plots": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0655,
                                46.402
                            ],
                            [
                                16.0655,
                                46.402
                            ],
                            [
                                16.0655,
                                46.4022
                            ],
                            [
                                16.0655,
                                46.4023
                            ],
                            [
                                16.0653,
                                46.4022
                            ],
                            [
                                16.064,
                                46.4022
                            ],
                            [
                                16.064,
                                46.402
                            ],
                            [
                                16.0655,
                                46.402
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 3,
                    "title": "",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ],
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ],
                                [
                                    581928.6559942313,
                                    140830.20728512574
                                ],
                                [
                                    581928.506288881,
                                    140841.32199976686
                                ],
                                [
                                    581913.2776352615,
                                    140830.00017188396
                                ],
                                [
                                    581813.3183008013,
                                    140828.65488370974
                                ],
                                [
                                    581813.6172891515,
                                    140806.42545447405
                                ],
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581813.3183008013 140806.42545447405,581928.9554041782 140841.32199976686)",
                    "plotSize": 2650,
                    "plotNumber": "1550",
                    "cadastralMunicipality": 329,
                    "archived": false
                }
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0657,
                                46.402
                            ],
                            [
                                16.0658,
                                46.402
                            ],
                            [
                                16.0659,
                                46.402
                            ],
                            [
                                16.0657,
                                46.4025
                            ],
                            [
                                16.0657,
                                46.4024
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0657,
                                46.402
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 4,
                    "title": "test",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ],
                                [
                                    581952.0230268631,
                                    140808.28859928716
                                ],
                                [
                                    581959.7122344008,
                                    140808.39219969139
                                ],
                                [
                                    581943.5851520284,
                                    140863.75858164858
                                ],
                                [
                                    581943.7348859881,
                                    140852.64386666194
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581936.4948928506 140808.18500860408,581959.7122344008 140863.75858164858)",
                    "plotSize": 598,
                    "plotNumber": "1581",
                    "cadastralMunicipality": 329,
                    "archived": false
                }
            }
        ]
    }
}
```

### Response: 200
```json
{
    "plots": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0649,
                                46.4145
                            ],
                            [
                                16.0649,
                                46.4146
                            ],
                            [
                                16.0649,
                                46.4146
                            ],
                            [
                                16.0648,
                                46.4149
                            ],
                            [
                                16.0647,
                                46.4149
                            ],
                            [
                                16.0645,
                                46.4149
                            ],
                            [
                                16.0646,
                                46.414
                            ],
                            [
                                16.0649,
                                46.414
                            ],
                            [
                                16.0649,
                                46.4145
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 1,
                    "title": "",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581864.1156457952,
                                    142196.69739037473
                                ],
                                [
                                    581863.9659938706,
                                    142207.81212831102
                                ],
                                [
                                    581863.9659938706,
                                    142207.81212831102
                                ],
                                [
                                    581855.8296419927,
                                    142241.05284228642
                                ],
                                [
                                    581848.1422473834,
                                    142240.9493510481
                                ],
                                [
                                    581832.7674581291,
                                    142240.74239773583
                                ],
                                [
                                    581841.8013383076,
                                    142140.813229342
                                ],
                                [
                                    581864.8639016511,
                                    142141.1237035282
                                ],
                                [
                                    581864.1156457952,
                                    142196.69739037473
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581832.7674581291 142140.813229342,581864.8639016511 142241.05284228642)",
                    "plotSize": 2564,
                    "plotNumber": "432/2",
                    "cadastralMunicipality": 329,
                    "archived": false
                }
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                13.5238,
                                45.5116
                            ],
                            [
                                13.5856,
                                45.4784
                            ],
                            [
                                13.5858,
                                45.4785
                            ],
                            [
                                13.5864,
                                45.4788
                            ],
                            [
                                13.5868,
                                45.4791
                            ],
                            [
                                13.5871,
                                45.4793
                            ],
                            [
                                13.5872,
                                45.4793
                            ],
                            [
                                13.5875,
                                45.4795
                            ],
                            [
                                13.5877,
                                45.4796
                            ],
                            [
                                13.5884,
                                45.48
                            ],
                            [
                                13.5886,
                                45.48
                            ],
                            [
                                13.5889,
                                45.4797
                            ],
                            [
                                13.5893,
                                45.4794
                            ],
                            [
                                13.5894,
                                45.4794
                            ],
                            [
                                13.5897,
                                45.4792
                            ],
                            [
                                13.5898,
                                45.4793
                            ],
                            [
                                13.59,
                                45.4796
                            ],
                            [
                                13.5902,
                                45.4798
                            ],
                            [
                                13.5904,
                                45.4802
                            ],
                            [
                                13.5905,
                                45.4804
                            ],
                            [
                                13.5906,
                                45.4805
                            ],
                            [
                                13.591,
                                45.4811
                            ],
                            [
                                13.5912,
                                45.4814
                            ],
                            [
                                13.5913,
                                45.4816
                            ],
                            [
                                13.5914,
                                45.4818
                            ],
                            [
                                13.5915,
                                45.4819
                            ],
                            [
                                13.5916,
                                45.4821
                            ],
                            [
                                13.5917,
                                45.4821
                            ],
                            [
                                13.5917,
                                45.4822
                            ],
                            [
                                13.5918,
                                45.4823
                            ],
                            [
                                13.5918,
                                45.4824
                            ],
                            [
                                13.5919,
                                45.4826
                            ],
                            [
                                13.592,
                                45.4827
                            ],
                            [
                                13.5922,
                                45.483
                            ],
                            [
                                13.5922,
                                45.483
                            ],
                            [
                                13.5924,
                                45.4834
                            ],
                            [
                                13.5926,
                                45.4834
                            ],
                            [
                                13.5926,
                                45.4833
                            ],
                            [
                                13.5926,
                                45.4832
                            ],
                            [
                                13.5929,
                                45.4833
                            ],
                            [
                                13.5929,
                                45.4835
                            ],
                            [
                                13.5928,
                                45.4835
                            ],
                            [
                                13.5928,
                                45.4836
                            ],
                            [
                                13.5928,
                                45.4837
                            ],
                            [
                                13.5928,
                                45.4839
                            ],
                            [
                                13.5928,
                                45.4843
                            ],
                            [
                                13.5928,
                                45.4847
                            ],
                            [
                                13.5928,
                                45.4848
                            ],
                            [
                                13.5929,
                                45.4851
                            ],
                            [
                                13.5928,
                                45.4851
                            ],
                            [
                                13.5923,
                                45.4852
                            ],
                            [
                                13.5924,
                                45.4856
                            ],
                            [
                                13.5924,
                                45.486
                            ],
                            [
                                13.5924,
                                45.4863
                            ],
                            [
                                13.5924,
                                45.4872
                            ],
                            [
                                13.5924,
                                45.4881
                            ],
                            [
                                13.5924,
                                45.4889
                            ],
                            [
                                13.592,
                                45.4896
                            ],
                            [
                                13.5914,
                                45.4905
                            ],
                            [
                                13.5912,
                                45.491
                            ],
                            [
                                13.591,
                                45.4912
                            ],
                            [
                                13.5908,
                                45.4916
                            ],
                            [
                                13.5903,
                                45.4923
                            ],
                            [
                                13.5896,
                                45.4918
                            ],
                            [
                                13.5895,
                                45.4919
                            ],
                            [
                                13.5894,
                                45.4919
                            ],
                            [
                                13.5891,
                                45.4921
                            ],
                            [
                                13.5886,
                                45.4925
                            ],
                            [
                                13.5884,
                                45.4927
                            ],
                            [
                                13.5882,
                                45.4928
                            ],
                            [
                                13.5881,
                                45.493
                            ],
                            [
                                13.5881,
                                45.493
                            ],
                            [
                                13.5881,
                                45.4931
                            ],
                            [
                                13.5883,
                                45.4937
                            ],
                            [
                                13.5884,
                                45.4942
                            ],
                            [
                                13.5886,
                                45.4945
                            ],
                            [
                                13.5886,
                                45.4945
                            ],
                            [
                                13.5886,
                                45.4946
                            ],
                            [
                                13.5889,
                                45.4949
                            ],
                            [
                                13.5886,
                                45.4951
                            ],
                            [
                                13.588,
                                45.4955
                            ],
                            [
                                13.5877,
                                45.4957
                            ],
                            [
                                13.5874,
                                45.496
                            ],
                            [
                                13.5867,
                                45.4965
                            ],
                            [
                                13.5861,
                                45.4969
                            ],
                            [
                                13.5853,
                                45.4975
                            ],
                            [
                                13.5848,
                                45.4978
                            ],
                            [
                                13.5847,
                                45.4979
                            ],
                            [
                                13.5844,
                                45.4981
                            ],
                            [
                                13.585,
                                45.4985
                            ],
                            [
                                13.5856,
                                45.4989
                            ],
                            [
                                13.5861,
                                45.4992
                            ],
                            [
                                13.5867,
                                45.4996
                            ],
                            [
                                13.5871,
                                45.5001
                            ],
                            [
                                13.5869,
                                45.5002
                            ],
                            [
                                13.5867,
                                45.5005
                            ],
                            [
                                13.5866,
                                45.5008
                            ],
                            [
                                13.5866,
                                45.501
                            ],
                            [
                                13.5866,
                                45.5011
                            ],
                            [
                                13.5867,
                                45.5012
                            ],
                            [
                                13.5868,
                                45.5014
                            ],
                            [
                                13.5869,
                                45.5015
                            ],
                            [
                                13.5871,
                                45.5017
                            ],
                            [
                                13.5876,
                                45.5022
                            ],
                            [
                                13.5878,
                                45.5023
                            ],
                            [
                                13.588,
                                45.5024
                            ],
                            [
                                13.5885,
                                45.5027
                            ],
                            [
                                13.5887,
                                45.5028
                            ],
                            [
                                13.5897,
                                45.5031
                            ],
                            [
                                13.59,
                                45.5032
                            ],
                            [
                                13.5903,
                                45.5032
                            ],
                            [
                                13.5903,
                                45.5032
                            ],
                            [
                                13.5903,
                                45.503
                            ],
                            [
                                13.5904,
                                45.5031
                            ],
                            [
                                13.5904,
                                45.503
                            ],
                            [
                                13.5906,
                                45.5031
                            ],
                            [
                                13.5912,
                                45.5031
                            ],
                            [
                                13.5921,
                                45.5032
                            ],
                            [
                                13.5926,
                                45.5033
                            ],
                            [
                                13.5929,
                                45.5033
                            ],
                            [
                                13.5929,
                                45.5033
                            ],
                            [
                                13.593,
                                45.5032
                            ],
                            [
                                13.5931,
                                45.5032
                            ],
                            [
                                13.5932,
                                45.5032
                            ],
                            [
                                13.5933,
                                45.5032
                            ],
                            [
                                13.5933,
                                45.5032
                            ],
                            [
                                13.5934,
                                45.5032
                            ],
                            [
                                13.5935,
                                45.5032
                            ],
                            [
                                13.5936,
                                45.5032
                            ],
                            [
                                13.5937,
                                45.5033
                            ],
                            [
                                13.5937,
                                45.5032
                            ],
                            [
                                13.5938,
                                45.5032
                            ],
                            [
                                13.5938,
                                45.5031
                            ],
                            [
                                13.5939,
                                45.503
                            ],
                            [
                                13.5939,
                                45.503
                            ],
                            [
                                13.5942,
                                45.5028
                            ],
                            [
                                13.5942,
                                45.5028
                            ],
                            [
                                13.5943,
                                45.5028
                            ],
                            [
                                13.5944,
                                45.503
                            ],
                            [
                                13.5943,
                                45.503
                            ],
                            [
                                13.5937,
                                45.5035
                            ],
                            [
                                13.5935,
                                45.5036
                            ],
                            [
                                13.5936,
                                45.5038
                            ],
                            [
                                13.5938,
                                45.504
                            ],
                            [
                                13.5939,
                                45.5041
                            ],
                            [
                                13.5939,
                                45.5041
                            ],
                            [
                                13.5939,
                                45.5042
                            ],
                            [
                                13.594,
                                45.5042
                            ],
                            [
                                13.5942,
                                45.5046
                            ],
                            [
                                13.5942,
                                45.5046
                            ],
                            [
                                13.5942,
                                45.5046
                            ],
                            [
                                13.5942,
                                45.5046
                            ],
                            [
                                13.5942,
                                45.5046
                            ],
                            [
                                13.5944,
                                45.5051
                            ],
                            [
                                13.5945,
                                45.5051
                            ],
                            [
                                13.5946,
                                45.5053
                            ],
                            [
                                13.5945,
                                45.5053
                            ],
                            [
                                13.5945,
                                45.5053
                            ],
                            [
                                13.5946,
                                45.5055
                            ],
                            [
                                13.5946,
                                45.5056
                            ],
                            [
                                13.5946,
                                45.5056
                            ],
                            [
                                13.5947,
                                45.5056
                            ],
                            [
                                13.5947,
                                45.5061
                            ],
                            [
                                13.5947,
                                45.5069
                            ],
                            [
                                13.5948,
                                45.5069
                            ],
                            [
                                13.5948,
                                45.507
                            ],
                            [
                                13.5948,
                                45.5072
                            ],
                            [
                                13.5948,
                                45.5074
                            ],
                            [
                                13.5948,
                                45.5075
                            ],
                            [
                                13.5948,
                                45.5075
                            ],
                            [
                                13.5948,
                                45.5075
                            ],
                            [
                                13.5948,
                                45.5075
                            ],
                            [
                                13.5949,
                                45.5079
                            ],
                            [
                                13.5948,
                                45.5079
                            ],
                            [
                                13.5948,
                                45.5079
                            ],
                            [
                                13.5949,
                                45.5079
                            ],
                            [
                                13.5949,
                                45.508
                            ],
                            [
                                13.5946,
                                45.5079
                            ],
                            [
                                13.5946,
                                45.5078
                            ],
                            [
                                13.5946,
                                45.5079
                            ],
                            [
                                13.5944,
                                45.5078
                            ],
                            [
                                13.5944,
                                45.5078
                            ],
                            [
                                13.5943,
                                45.5078
                            ],
                            [
                                13.5943,
                                45.5078
                            ],
                            [
                                13.5943,
                                45.5078
                            ],
                            [
                                13.5944,
                                45.5078
                            ],
                            [
                                13.5946,
                                45.5079
                            ],
                            [
                                13.5946,
                                45.5079
                            ],
                            [
                                13.5946,
                                45.5079
                            ],
                            [
                                13.5949,
                                45.508
                            ],
                            [
                                13.5949,
                                45.508
                            ],
                            [
                                13.5947,
                                45.5082
                            ],
                            [
                                13.5945,
                                45.5083
                            ],
                            [
                                13.5943,
                                45.5084
                            ],
                            [
                                13.5942,
                                45.5085
                            ],
                            [
                                13.5939,
                                45.5087
                            ],
                            [
                                13.5937,
                                45.5088
                            ],
                            [
                                13.5936,
                                45.5089
                            ],
                            [
                                13.5936,
                                45.5089
                            ],
                            [
                                13.5936,
                                45.509
                            ],
                            [
                                13.5932,
                                45.5088
                            ],
                            [
                                13.5932,
                                45.5089
                            ],
                            [
                                13.5935,
                                45.509
                            ],
                            [
                                13.5935,
                                45.5091
                            ],
                            [
                                13.5934,
                                45.5093
                            ],
                            [
                                13.5934,
                                45.5096
                            ],
                            [
                                13.5934,
                                45.5098
                            ],
                            [
                                13.5935,
                                45.51
                            ],
                            [
                                13.5937,
                                45.5103
                            ],
                            [
                                13.5938,
                                45.5106
                            ],
                            [
                                13.594,
                                45.5107
                            ],
                            [
                                13.5943,
                                45.5109
                            ],
                            [
                                13.594,
                                45.5111
                            ],
                            [
                                13.594,
                                45.5112
                            ],
                            [
                                13.594,
                                45.5114
                            ],
                            [
                                13.594,
                                45.5115
                            ],
                            [
                                13.5939,
                                45.5115
                            ],
                            [
                                13.5939,
                                45.5115
                            ],
                            [
                                13.5939,
                                45.5115
                            ],
                            [
                                13.5937,
                                45.5115
                            ],
                            [
                                13.5936,
                                45.5114
                            ],
                            [
                                13.5936,
                                45.5114
                            ],
                            [
                                13.5935,
                                45.5114
                            ],
                            [
                                13.5935,
                                45.5115
                            ],
                            [
                                13.5936,
                                45.5115
                            ],
                            [
                                13.5936,
                                45.5115
                            ],
                            [
                                13.5936,
                                45.5115
                            ],
                            [
                                13.5939,
                                45.5115
                            ],
                            [
                                13.5939,
                                45.5116
                            ],
                            [
                                13.5939,
                                45.5115
                            ],
                            [
                                13.594,
                                45.5116
                            ],
                            [
                                13.594,
                                45.5118
                            ],
                            [
                                13.594,
                                45.512
                            ],
                            [
                                13.5935,
                                45.5119
                            ],
                            [
                                13.5935,
                                45.5119
                            ],
                            [
                                13.5935,
                                45.5119
                            ],
                            [
                                13.5931,
                                45.5118
                            ],
                            [
                                13.5931,
                                45.5118
                            ],
                            [
                                13.593,
                                45.5118
                            ],
                            [
                                13.5929,
                                45.5118
                            ],
                            [
                                13.5929,
                                45.5118
                            ],
                            [
                                13.593,
                                45.5118
                            ],
                            [
                                13.593,
                                45.5118
                            ],
                            [
                                13.5931,
                                45.5118
                            ],
                            [
                                13.5935,
                                45.5119
                            ],
                            [
                                13.5934,
                                45.5119
                            ],
                            [
                                13.5935,
                                45.5119
                            ],
                            [
                                13.594,
                                45.512
                            ],
                            [
                                13.594,
                                45.512
                            ],
                            [
                                13.5939,
                                45.5121
                            ],
                            [
                                13.5939,
                                45.5121
                            ],
                            [
                                13.5939,
                                45.5122
                            ],
                            [
                                13.5939,
                                45.5122
                            ],
                            [
                                13.5937,
                                45.5122
                            ],
                            [
                                13.5937,
                                45.5123
                            ],
                            [
                                13.5938,
                                45.5123
                            ],
                            [
                                13.5938,
                                45.5123
                            ],
                            [
                                13.5937,
                                45.5124
                            ],
                            [
                                13.5937,
                                45.5124
                            ],
                            [
                                13.5932,
                                45.5123
                            ],
                            [
                                13.5932,
                                45.5123
                            ],
                            [
                                13.5932,
                                45.5123
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5924,
                                45.5121
                            ],
                            [
                                13.5924,
                                45.5122
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5926,
                                45.5122
                            ],
                            [
                                13.5932,
                                45.5124
                            ],
                            [
                                13.5932,
                                45.5124
                            ],
                            [
                                13.5932,
                                45.5124
                            ],
                            [
                                13.5937,
                                45.5125
                            ],
                            [
                                13.5935,
                                45.5126
                            ],
                            [
                                13.5935,
                                45.5127
                            ],
                            [
                                13.5934,
                                45.5128
                            ],
                            [
                                13.5933,
                                45.5129
                            ],
                            [
                                13.5932,
                                45.513
                            ],
                            [
                                13.5931,
                                45.5131
                            ],
                            [
                                13.5931,
                                45.513
                            ],
                            [
                                13.5931,
                                45.5131
                            ],
                            [
                                13.5931,
                                45.5131
                            ],
                            [
                                13.5931,
                                45.5131
                            ],
                            [
                                13.593,
                                45.5132
                            ],
                            [
                                13.593,
                                45.5132
                            ],
                            [
                                13.5929,
                                45.5132
                            ],
                            [
                                13.5928,
                                45.5133
                            ],
                            [
                                13.5927,
                                45.5133
                            ],
                            [
                                13.5926,
                                45.5133
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5925,
                                45.5127
                            ],
                            [
                                13.5925,
                                45.5127
                            ],
                            [
                                13.5924,
                                45.5127
                            ],
                            [
                                13.5924,
                                45.5125
                            ],
                            [
                                13.5924,
                                45.5125
                            ],
                            [
                                13.5924,
                                45.5125
                            ],
                            [
                                13.5923,
                                45.5125
                            ],
                            [
                                13.5923,
                                45.5126
                            ],
                            [
                                13.5924,
                                45.5126
                            ],
                            [
                                13.5924,
                                45.5127
                            ],
                            [
                                13.5924,
                                45.5127
                            ],
                            [
                                13.5924,
                                45.5127
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5925,
                                45.513
                            ],
                            [
                                13.5926,
                                45.5133
                            ],
                            [
                                13.5925,
                                45.5133
                            ],
                            [
                                13.5925,
                                45.5133
                            ],
                            [
                                13.5923,
                                45.5133
                            ],
                            [
                                13.5922,
                                45.5133
                            ],
                            [
                                13.5914,
                                45.5134
                            ],
                            [
                                13.5905,
                                45.5135
                            ],
                            [
                                13.5903,
                                45.5133
                            ],
                            [
                                13.5904,
                                45.5133
                            ],
                            [
                                13.5903,
                                45.5132
                            ],
                            [
                                13.5903,
                                45.5132
                            ],
                            [
                                13.5901,
                                45.513
                            ],
                            [
                                13.5901,
                                45.5129
                            ],
                            [
                                13.5901,
                                45.5129
                            ],
                            [
                                13.5901,
                                45.5129
                            ],
                            [
                                13.5899,
                                45.5127
                            ],
                            [
                                13.5899,
                                45.5126
                            ],
                            [
                                13.5898,
                                45.5125
                            ],
                            [
                                13.5897,
                                45.5125
                            ],
                            [
                                13.59,
                                45.513
                            ],
                            [
                                13.5903,
                                45.5133
                            ],
                            [
                                13.5902,
                                45.5133
                            ],
                            [
                                13.5903,
                                45.5133
                            ],
                            [
                                13.5903,
                                45.5133
                            ],
                            [
                                13.5904,
                                45.5134
                            ],
                            [
                                13.5903,
                                45.5135
                            ],
                            [
                                13.5902,
                                45.5135
                            ],
                            [
                                13.5902,
                                45.5134
                            ],
                            [
                                13.5901,
                                45.5134
                            ],
                            [
                                13.5901,
                                45.5134
                            ],
                            [
                                13.5899,
                                45.5134
                            ],
                            [
                                13.5897,
                                45.5134
                            ],
                            [
                                13.5892,
                                45.5134
                            ],
                            [
                                13.5892,
                                45.5134
                            ],
                            [
                                13.5891,
                                45.5134
                            ],
                            [
                                13.5891,
                                45.5134
                            ],
                            [
                                13.5891,
                                45.5133
                            ],
                            [
                                13.5889,
                                45.5132
                            ],
                            [
                                13.5889,
                                45.5131
                            ],
                            [
                                13.5888,
                                45.5131
                            ],
                            [
                                13.5888,
                                45.5131
                            ],
                            [
                                13.5887,
                                45.513
                            ],
                            [
                                13.5878,
                                45.5129
                            ],
                            [
                                13.5875,
                                45.5129
                            ],
                            [
                                13.5872,
                                45.5129
                            ],
                            [
                                13.5869,
                                45.5128
                            ],
                            [
                                13.5866,
                                45.5128
                            ],
                            [
                                13.5866,
                                45.5128
                            ],
                            [
                                13.5866,
                                45.5128
                            ],
                            [
                                13.5866,
                                45.5128
                            ],
                            [
                                13.5866,
                                45.5128
                            ],
                            [
                                13.5864,
                                45.5128
                            ],
                            [
                                13.5863,
                                45.5129
                            ],
                            [
                                13.5862,
                                45.513
                            ],
                            [
                                13.586,
                                45.513
                            ],
                            [
                                13.5853,
                                45.513
                            ],
                            [
                                13.5853,
                                45.513
                            ],
                            [
                                13.585,
                                45.513
                            ],
                            [
                                13.5849,
                                45.513
                            ],
                            [
                                13.5845,
                                45.513
                            ],
                            [
                                13.5841,
                                45.5132
                            ],
                            [
                                13.584,
                                45.5132
                            ],
                            [
                                13.5838,
                                45.5132
                            ],
                            [
                                13.5838,
                                45.5132
                            ],
                            [
                                13.5838,
                                45.5131
                            ],
                            [
                                13.5837,
                                45.5131
                            ],
                            [
                                13.5837,
                                45.5132
                            ],
                            [
                                13.5837,
                                45.5132
                            ],
                            [
                                13.5834,
                                45.5133
                            ],
                            [
                                13.5827,
                                45.5136
                            ],
                            [
                                13.5825,
                                45.5136
                            ],
                            [
                                13.5822,
                                45.5137
                            ],
                            [
                                13.5819,
                                45.5138
                            ],
                            [
                                13.5816,
                                45.5139
                            ],
                            [
                                13.5816,
                                45.5139
                            ],
                            [
                                13.5815,
                                45.5139
                            ],
                            [
                                13.5815,
                                45.5139
                            ],
                            [
                                13.5815,
                                45.5139
                            ],
                            [
                                13.5815,
                                45.514
                            ],
                            [
                                13.5814,
                                45.5141
                            ],
                            [
                                13.5813,
                                45.5141
                            ],
                            [
                                13.5812,
                                45.5142
                            ],
                            [
                                13.581,
                                45.5143
                            ],
                            [
                                13.5808,
                                45.5144
                            ],
                            [
                                13.5807,
                                45.5145
                            ],
                            [
                                13.5804,
                                45.5147
                            ],
                            [
                                13.5803,
                                45.5148
                            ],
                            [
                                13.5801,
                                45.5149
                            ],
                            [
                                13.5799,
                                45.515
                            ],
                            [
                                13.5797,
                                45.5151
                            ],
                            [
                                13.5795,
                                45.5152
                            ],
                            [
                                13.5792,
                                45.5153
                            ],
                            [
                                13.5785,
                                45.5156
                            ],
                            [
                                13.5782,
                                45.5157
                            ],
                            [
                                13.5782,
                                45.5157
                            ],
                            [
                                13.5782,
                                45.5157
                            ],
                            [
                                13.5781,
                                45.5158
                            ],
                            [
                                13.578,
                                45.5158
                            ],
                            [
                                13.578,
                                45.5158
                            ],
                            [
                                13.578,
                                45.5158
                            ],
                            [
                                13.5778,
                                45.5157
                            ],
                            [
                                13.5778,
                                45.5157
                            ],
                            [
                                13.578,
                                45.5159
                            ],
                            [
                                13.5779,
                                45.5159
                            ],
                            [
                                13.5777,
                                45.516
                            ],
                            [
                                13.5777,
                                45.516
                            ],
                            [
                                13.5775,
                                45.5159
                            ],
                            [
                                13.5774,
                                45.5159
                            ],
                            [
                                13.5771,
                                45.5159
                            ],
                            [
                                13.5768,
                                45.5159
                            ],
                            [
                                13.5765,
                                45.5159
                            ],
                            [
                                13.5765,
                                45.5158
                            ],
                            [
                                13.5764,
                                45.5158
                            ],
                            [
                                13.5764,
                                45.5158
                            ],
                            [
                                13.5764,
                                45.5158
                            ],
                            [
                                13.5764,
                                45.5158
                            ],
                            [
                                13.5756,
                                45.5157
                            ],
                            [
                                13.5757,
                                45.5154
                            ],
                            [
                                13.5755,
                                45.5154
                            ],
                            [
                                13.5754,
                                45.5153
                            ],
                            [
                                13.5752,
                                45.5153
                            ],
                            [
                                13.575,
                                45.5152
                            ],
                            [
                                13.5749,
                                45.5151
                            ],
                            [
                                13.5747,
                                45.5152
                            ],
                            [
                                13.5745,
                                45.5151
                            ],
                            [
                                13.5741,
                                45.5147
                            ],
                            [
                                13.574,
                                45.5146
                            ],
                            [
                                13.5741,
                                45.5145
                            ],
                            [
                                13.574,
                                45.5145
                            ],
                            [
                                13.5739,
                                45.5146
                            ],
                            [
                                13.5737,
                                45.5143
                            ],
                            [
                                13.5738,
                                45.5142
                            ],
                            [
                                13.5739,
                                45.5142
                            ],
                            [
                                13.5739,
                                45.5142
                            ],
                            [
                                13.5739,
                                45.5142
                            ],
                            [
                                13.5737,
                                45.514
                            ],
                            [
                                13.5737,
                                45.514
                            ],
                            [
                                13.573,
                                45.5137
                            ],
                            [
                                13.5729,
                                45.5138
                            ],
                            [
                                13.5726,
                                45.5139
                            ],
                            [
                                13.572,
                                45.5143
                            ],
                            [
                                13.5716,
                                45.5146
                            ],
                            [
                                13.5715,
                                45.5146
                            ],
                            [
                                13.5715,
                                45.5148
                            ],
                            [
                                13.5715,
                                45.5148
                            ],
                            [
                                13.5715,
                                45.5149
                            ],
                            [
                                13.5713,
                                45.5151
                            ],
                            [
                                13.5711,
                                45.5152
                            ],
                            [
                                13.5709,
                                45.5154
                            ],
                            [
                                13.5708,
                                45.5155
                            ],
                            [
                                13.5707,
                                45.5156
                            ],
                            [
                                13.5707,
                                45.5156
                            ],
                            [
                                13.5705,
                                45.5157
                            ],
                            [
                                13.5703,
                                45.5159
                            ],
                            [
                                13.5703,
                                45.5158
                            ],
                            [
                                13.5702,
                                45.5158
                            ],
                            [
                                13.57,
                                45.5156
                            ],
                            [
                                13.57,
                                45.5157
                            ],
                            [
                                13.5701,
                                45.5158
                            ],
                            [
                                13.5698,
                                45.516
                            ],
                            [
                                13.5697,
                                45.5159
                            ],
                            [
                                13.5697,
                                45.516
                            ],
                            [
                                13.5697,
                                45.516
                            ],
                            [
                                13.5695,
                                45.5162
                            ],
                            [
                                13.5694,
                                45.5161
                            ],
                            [
                                13.5693,
                                45.5162
                            ],
                            [
                                13.5694,
                                45.5162
                            ],
                            [
                                13.5689,
                                45.5166
                            ],
                            [
                                13.5689,
                                45.5166
                            ],
                            [
                                13.5688,
                                45.5167
                            ],
                            [
                                13.5688,
                                45.5167
                            ],
                            [
                                13.5688,
                                45.5167
                            ],
                            [
                                13.5687,
                                45.517
                            ],
                            [
                                13.5687,
                                45.517
                            ],
                            [
                                13.5687,
                                45.517
                            ],
                            [
                                13.5687,
                                45.517
                            ],
                            [
                                13.5686,
                                45.5175
                            ],
                            [
                                13.5686,
                                45.5175
                            ],
                            [
                                13.5684,
                                45.518
                            ],
                            [
                                13.5683,
                                45.5185
                            ],
                            [
                                13.5682,
                                45.5188
                            ],
                            [
                                13.568,
                                45.5188
                            ],
                            [
                                13.568,
                                45.5188
                            ],
                            [
                                13.568,
                                45.5188
                            ],
                            [
                                13.5678,
                                45.5191
                            ],
                            [
                                13.5677,
                                45.5193
                            ],
                            [
                                13.5674,
                                45.5198
                            ],
                            [
                                13.5674,
                                45.5199
                            ],
                            [
                                13.5672,
                                45.52
                            ],
                            [
                                13.567,
                                45.5202
                            ],
                            [
                                13.5669,
                                45.5204
                            ],
                            [
                                13.5666,
                                45.5208
                            ],
                            [
                                13.5664,
                                45.5211
                            ],
                            [
                                13.5663,
                                45.5215
                            ],
                            [
                                13.5663,
                                45.5219
                            ],
                            [
                                13.5664,
                                45.5225
                            ],
                            [
                                13.5665,
                                45.5228
                            ],
                            [
                                13.5666,
                                45.5229
                            ],
                            [
                                13.5666,
                                45.5229
                            ],
                            [
                                13.5668,
                                45.523
                            ],
                            [
                                13.5669,
                                45.523
                            ],
                            [
                                13.5669,
                                45.523
                            ],
                            [
                                13.5669,
                                45.5231
                            ],
                            [
                                13.5669,
                                45.5231
                            ],
                            [
                                13.5669,
                                45.5231
                            ],
                            [
                                13.5669,
                                45.5232
                            ],
                            [
                                13.5668,
                                45.5232
                            ],
                            [
                                13.5668,
                                45.5233
                            ],
                            [
                                13.5668,
                                45.5233
                            ],
                            [
                                13.5668,
                                45.5233
                            ],
                            [
                                13.5668,
                                45.5233
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5234
                            ],
                            [
                                13.5668,
                                45.5237
                            ],
                            [
                                13.5668,
                                45.5237
                            ],
                            [
                                13.5668,
                                45.5238
                            ],
                            [
                                13.5668,
                                45.524
                            ],
                            [
                                13.5668,
                                45.5241
                            ],
                            [
                                13.5668,
                                45.5243
                            ],
                            [
                                13.567,
                                45.5249
                            ],
                            [
                                13.5671,
                                45.525
                            ],
                            [
                                13.5671,
                                45.525
                            ],
                            [
                                13.5671,
                                45.525
                            ],
                            [
                                13.5671,
                                45.5251
                            ],
                            [
                                13.5672,
                                45.5254
                            ],
                            [
                                13.5672,
                                45.5255
                            ],
                            [
                                13.5672,
                                45.5255
                            ],
                            [
                                13.5672,
                                45.5255
                            ],
                            [
                                13.5672,
                                45.5255
                            ],
                            [
                                13.5671,
                                45.5255
                            ],
                            [
                                13.5672,
                                45.5256
                            ],
                            [
                                13.5672,
                                45.5256
                            ],
                            [
                                13.5672,
                                45.5256
                            ],
                            [
                                13.5672,
                                45.5256
                            ],
                            [
                                13.5673,
                                45.5256
                            ],
                            [
                                13.5673,
                                45.5256
                            ],
                            [
                                13.5673,
                                45.5256
                            ],
                            [
                                13.5673,
                                45.5257
                            ],
                            [
                                13.5669,
                                45.526
                            ],
                            [
                                13.5668,
                                45.5262
                            ],
                            [
                                13.5664,
                                45.5261
                            ],
                            [
                                13.5663,
                                45.5262
                            ],
                            [
                                13.5665,
                                45.5265
                            ],
                            [
                                13.5669,
                                45.5271
                            ],
                            [
                                13.567,
                                45.5272
                            ],
                            [
                                13.567,
                                45.5273
                            ],
                            [
                                13.567,
                                45.5273
                            ],
                            [
                                13.567,
                                45.5274
                            ],
                            [
                                13.567,
                                45.5274
                            ],
                            [
                                13.567,
                                45.5275
                            ],
                            [
                                13.5669,
                                45.5275
                            ],
                            [
                                13.5669,
                                45.5276
                            ],
                            [
                                13.5668,
                                45.5276
                            ],
                            [
                                13.5668,
                                45.5276
                            ],
                            [
                                13.5667,
                                45.5276
                            ],
                            [
                                13.5667,
                                45.5276
                            ],
                            [
                                13.5668,
                                45.5276
                            ],
                            [
                                13.5665,
                                45.5279
                            ],
                            [
                                13.5664,
                                45.5278
                            ],
                            [
                                13.5664,
                                45.5279
                            ],
                            [
                                13.5665,
                                45.5279
                            ],
                            [
                                13.5663,
                                45.5281
                            ],
                            [
                                13.5662,
                                45.5281
                            ],
                            [
                                13.5662,
                                45.5281
                            ],
                            [
                                13.5663,
                                45.5281
                            ],
                            [
                                13.5661,
                                45.5284
                            ],
                            [
                                13.566,
                                45.5283
                            ],
                            [
                                13.566,
                                45.5284
                            ],
                            [
                                13.5661,
                                45.5284
                            ],
                            [
                                13.5662,
                                45.5284
                            ],
                            [
                                13.566,
                                45.5286
                            ],
                            [
                                13.5659,
                                45.5287
                            ],
                            [
                                13.5659,
                                45.5287
                            ],
                            [
                                13.5658,
                                45.5287
                            ],
                            [
                                13.5658,
                                45.5287
                            ],
                            [
                                13.5658,
                                45.5287
                            ],
                            [
                                13.5657,
                                45.5287
                            ],
                            [
                                13.5657,
                                45.5287
                            ],
                            [
                                13.5658,
                                45.5288
                            ],
                            [
                                13.5657,
                                45.5288
                            ],
                            [
                                13.5654,
                                45.5289
                            ],
                            [
                                13.5653,
                                45.5289
                            ],
                            [
                                13.5653,
                                45.5289
                            ],
                            [
                                13.5654,
                                45.529
                            ],
                            [
                                13.565,
                                45.5291
                            ],
                            [
                                13.565,
                                45.5291
                            ],
                            [
                                13.565,
                                45.5291
                            ],
                            [
                                13.5649,
                                45.5291
                            ],
                            [
                                13.565,
                                45.5291
                            ],
                            [
                                13.5648,
                                45.5293
                            ],
                            [
                                13.5645,
                                45.5295
                            ],
                            [
                                13.5644,
                                45.5295
                            ],
                            [
                                13.5644,
                                45.5296
                            ],
                            [
                                13.5643,
                                45.5296
                            ],
                            [
                                13.5642,
                                45.5296
                            ],
                            [
                                13.564,
                                45.5297
                            ],
                            [
                                13.564,
                                45.5297
                            ],
                            [
                                13.564,
                                45.5297
                            ],
                            [
                                13.5639,
                                45.5297
                            ],
                            [
                                13.564,
                                45.5297
                            ],
                            [
                                13.5637,
                                45.5298
                            ],
                            [
                                13.5635,
                                45.5299
                            ],
                            [
                                13.5634,
                                45.5299
                            ],
                            [
                                13.5631,
                                45.5301
                            ],
                            [
                                13.563,
                                45.5301
                            ],
                            [
                                13.563,
                                45.5301
                            ],
                            [
                                13.563,
                                45.5302
                            ],
                            [
                                13.563,
                                45.5302
                            ],
                            [
                                13.563,
                                45.5302
                            ],
                            [
                                13.5629,
                                45.5302
                            ],
                            [
                                13.5629,
                                45.5303
                            ],
                            [
                                13.5629,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5303
                            ],
                            [
                                13.563,
                                45.5304
                            ],
                            [
                                13.5631,
                                45.5304
                            ],
                            [
                                13.5631,
                                45.5304
                            ],
                            [
                                13.5631,
                                45.5304
                            ],
                            [
                                13.5631,
                                45.5304
                            ],
                            [
                                13.564,
                                45.5304
                            ],
                            [
                                13.564,
                                45.5305
                            ],
                            [
                                13.564,
                                45.5305
                            ],
                            [
                                13.564,
                                45.5304
                            ],
                            [
                                13.5642,
                                45.5305
                            ],
                            [
                                13.5643,
                                45.5305
                            ],
                            [
                                13.5646,
                                45.5305
                            ],
                            [
                                13.5646,
                                45.5305
                            ],
                            [
                                13.5646,
                                45.5305
                            ],
                            [
                                13.5646,
                                45.5305
                            ],
                            [
                                13.5651,
                                45.5305
                            ],
                            [
                                13.5651,
                                45.5305
                            ],
                            [
                                13.5651,
                                45.5305
                            ],
                            [
                                13.5651,
                                45.5305
                            ],
                            [
                                13.5651,
                                45.5305
                            ],
                            [
                                13.5652,
                                45.5305
                            ],
                            [
                                13.5656,
                                45.5304
                            ],
                            [
                                13.5658,
                                45.5304
                            ],
                            [
                                13.5663,
                                45.5304
                            ],
                            [
                                13.5663,
                                45.5303
                            ],
                            [
                                13.5663,
                                45.5303
                            ],
                            [
                                13.5666,
                                45.5302
                            ],
                            [
                                13.567,
                                45.5301
                            ],
                            [
                                13.5671,
                                45.5301
                            ],
                            [
                                13.5676,
                                45.5301
                            ],
                            [
                                13.5676,
                                45.5301
                            ],
                            [
                                13.5676,
                                45.5301
                            ],
                            [
                                13.5676,
                                45.5301
                            ],
                            [
                                13.5678,
                                45.5301
                            ],
                            [
                                13.5681,
                                45.53
                            ],
                            [
                                13.5683,
                                45.53
                            ],
                            [
                                13.5685,
                                45.5299
                            ],
                            [
                                13.5686,
                                45.5299
                            ],
                            [
                                13.5688,
                                45.5299
                            ],
                            [
                                13.5689,
                                45.5298
                            ],
                            [
                                13.5691,
                                45.5298
                            ],
                            [
                                13.569,
                                45.5297
                            ],
                            [
                                13.5695,
                                45.5296
                            ],
                            [
                                13.5698,
                                45.5295
                            ],
                            [
                                13.5701,
                                45.5294
                            ],
                            [
                                13.5704,
                                45.5294
                            ],
                            [
                                13.5705,
                                45.5293
                            ],
                            [
                                13.5707,
                                45.5293
                            ],
                            [
                                13.5713,
                                45.5292
                            ],
                            [
                                13.5723,
                                45.529
                            ],
                            [
                                13.5726,
                                45.5289
                            ],
                            [
                                13.573,
                                45.5289
                            ],
                            [
                                13.5733,
                                45.5288
                            ],
                            [
                                13.5735,
                                45.5287
                            ],
                            [
                                13.574,
                                45.5286
                            ],
                            [
                                13.5742,
                                45.5285
                            ],
                            [
                                13.5744,
                                45.5284
                            ],
                            [
                                13.5744,
                                45.5284
                            ],
                            [
                                13.5748,
                                45.5282
                            ],
                            [
                                13.5752,
                                45.528
                            ],
                            [
                                13.5753,
                                45.528
                            ],
                            [
                                13.5757,
                                45.5278
                            ],
                            [
                                13.5761,
                                45.5275
                            ],
                            [
                                13.5761,
                                45.5275
                            ],
                            [
                                13.5765,
                                45.5273
                            ],
                            [
                                13.5769,
                                45.527
                            ],
                            [
                                13.5771,
                                45.5269
                            ],
                            [
                                13.5773,
                                45.5268
                            ],
                            [
                                13.5775,
                                45.5267
                            ],
                            [
                                13.5779,
                                45.5265
                            ],
                            [
                                13.5781,
                                45.5264
                            ],
                            [
                                13.5785,
                                45.5262
                            ],
                            [
                                13.5787,
                                45.5261
                            ],
                            [
                                13.5787,
                                45.5261
                            ],
                            [
                                13.5789,
                                45.526
                            ],
                            [
                                13.5791,
                                45.5259
                            ],
                            [
                                13.5794,
                                45.5258
                            ],
                            [
                                13.5794,
                                45.5258
                            ],
                            [
                                13.5795,
                                45.5257
                            ],
                            [
                                13.5799,
                                45.5255
                            ],
                            [
                                13.5799,
                                45.5255
                            ],
                            [
                                13.5801,
                                45.5254
                            ],
                            [
                                13.5801,
                                45.5254
                            ],
                            [
                                13.5801,
                                45.5254
                            ],
                            [
                                13.5801,
                                45.5254
                            ],
                            [
                                13.5803,
                                45.5253
                            ],
                            [
                                13.5803,
                                45.5253
                            ],
                            [
                                13.5805,
                                45.5255
                            ],
                            [
                                13.5805,
                                45.5255
                            ],
                            [
                                13.5804,
                                45.5253
                            ],
                            [
                                13.5804,
                                45.5253
                            ],
                            [
                                13.5804,
                                45.5253
                            ],
                            [
                                13.5805,
                                45.5253
                            ],
                            [
                                13.5807,
                                45.5252
                            ],
                            [
                                13.5807,
                                45.5252
                            ],
                            [
                                13.5807,
                                45.5252
                            ],
                            [
                                13.5807,
                                45.5252
                            ],
                            [
                                13.581,
                                45.5252
                            ],
                            [
                                13.581,
                                45.5252
                            ],
                            [
                                13.581,
                                45.5252
                            ],
                            [
                                13.581,
                                45.5252
                            ],
                            [
                                13.5813,
                                45.5252
                            ],
                            [
                                13.5815,
                                45.5252
                            ],
                            [
                                13.5815,
                                45.5252
                            ],
                            [
                                13.5815,
                                45.5252
                            ],
                            [
                                13.5815,
                                45.5252
                            ],
                            [
                                13.5815,
                                45.5252
                            ],
                            [
                                13.5819,
                                45.5252
                            ],
                            [
                                13.5819,
                                45.5252
                            ],
                            [
                                13.5819,
                                45.5252
                            ],
                            [
                                13.5819,
                                45.5252
                            ],
                            [
                                13.582,
                                45.5253
                            ],
                            [
                                13.5825,
                                45.5254
                            ],
                            [
                                13.5826,
                                45.5254
                            ],
                            [
                                13.5825,
                                45.5254
                            ],
                            [
                                13.5826,
                                45.5254
                            ],
                            [
                                13.5826,
                                45.5254
                            ],
                            [
                                13.5828,
                                45.5255
                            ],
                            [
                                13.5826,
                                45.5256
                            ],
                            [
                                13.5825,
                                45.5256
                            ],
                            [
                                13.5825,
                                45.5257
                            ],
                            [
                                13.5827,
                                45.5258
                            ],
                            [
                                13.5827,
                                45.5259
                            ],
                            [
                                13.583,
                                45.5259
                            ],
                            [
                                13.5831,
                                45.5259
                            ],
                            [
                                13.5832,
                                45.526
                            ],
                            [
                                13.5833,
                                45.526
                            ],
                            [
                                13.5835,
                                45.5258
                            ],
                            [
                                13.5836,
                                45.5259
                            ],
                            [
                                13.5837,
                                45.526
                            ],
                            [
                                13.5838,
                                45.526
                            ],
                            [
                                13.584,
                                45.5261
                            ],
                            [
                                13.5843,
                                45.5262
                            ],
                            [
                                13.5848,
                                45.5262
                            ],
                            [
                                13.5852,
                                45.5262
                            ],
                            [
                                13.5855,
                                45.5262
                            ],
                            [
                                13.5859,
                                45.5262
                            ],
                            [
                                13.5865,
                                45.5262
                            ],
                            [
                                13.5871,
                                45.5262
                            ],
                            [
                                13.5875,
                                45.5262
                            ],
                            [
                                13.5881,
                                45.5262
                            ],
                            [
                                13.5887,
                                45.5261
                            ],
                            [
                                13.589,
                                45.526
                            ],
                            [
                                13.5895,
                                45.5259
                            ],
                            [
                                13.5898,
                                45.5257
                            ],
                            [
                                13.5902,
                                45.5256
                            ],
                            [
                                13.5902,
                                45.5256
                            ],
                            [
                                13.5905,
                                45.5256
                            ],
                            [
                                13.5905,
                                45.5256
                            ],
                            [
                                13.5907,
                                45.5256
                            ],
                            [
                                13.5909,
                                45.5257
                            ],
                            [
                                13.591,
                                45.5257
                            ],
                            [
                                13.591,
                                45.5257
                            ],
                            [
                                13.5911,
                                45.5258
                            ],
                            [
                                13.5915,
                                45.526
                            ],
                            [
                                13.5919,
                                45.5262
                            ],
                            [
                                13.5921,
                                45.5263
                            ],
                            [
                                13.5926,
                                45.5264
                            ],
                            [
                                13.5929,
                                45.5264
                            ],
                            [
                                13.5931,
                                45.5264
                            ],
                            [
                                13.5936,
                                45.5264
                            ],
                            [
                                13.5941,
                                45.5264
                            ],
                            [
                                13.5947,
                                45.5263
                            ],
                            [
                                13.5954,
                                45.5263
                            ],
                            [
                                13.5959,
                                45.5263
                            ],
                            [
                                13.5965,
                                45.5263
                            ],
                            [
                                13.5969,
                                45.5262
                            ],
                            [
                                13.5973,
                                45.5261
                            ],
                            [
                                13.5976,
                                45.5261
                            ],
                            [
                                13.5977,
                                45.5261
                            ],
                            [
                                13.5978,
                                45.526
                            ],
                            [
                                13.598,
                                45.526
                            ],
                            [
                                13.598,
                                45.526
                            ],
                            [
                                13.5981,
                                45.526
                            ],
                            [
                                13.5981,
                                45.526
                            ],
                            [
                                13.5981,
                                45.526
                            ],
                            [
                                13.5982,
                                45.526
                            ],
                            [
                                13.5986,
                                45.5258
                            ],
                            [
                                13.5986,
                                45.5258
                            ],
                            [
                                13.5988,
                                45.5257
                            ],
                            [
                                13.5988,
                                45.5257
                            ],
                            [
                                13.5988,
                                45.5257
                            ],
                            [
                                13.5988,
                                45.5256
                            ],
                            [
                                13.5988,
                                45.5256
                            ],
                            [
                                13.599,
                                45.5256
                            ],
                            [
                                13.599,
                                45.5256
                            ],
                            [
                                13.599,
                                45.5256
                            ],
                            [
                                13.599,
                                45.5256
                            ],
                            [
                                13.5991,
                                45.5256
                            ],
                            [
                                13.5991,
                                45.5255
                            ],
                            [
                                13.5992,
                                45.5255
                            ],
                            [
                                13.5994,
                                45.5254
                            ],
                            [
                                13.5995,
                                45.5254
                            ],
                            [
                                13.5997,
                                45.5254
                            ],
                            [
                                13.5998,
                                45.5253
                            ],
                            [
                                13.5999,
                                45.5253
                            ],
                            [
                                13.5999,
                                45.5253
                            ],
                            [
                                13.5999,
                                45.5254
                            ],
                            [
                                13.6,
                                45.5253
                            ],
                            [
                                13.6,
                                45.5254
                            ],
                            [
                                13.6001,
                                45.5254
                            ],
                            [
                                13.6002,
                                45.5254
                            ],
                            [
                                13.6003,
                                45.5255
                            ],
                            [
                                13.6004,
                                45.5256
                            ],
                            [
                                13.6005,
                                45.5257
                            ],
                            [
                                13.6005,
                                45.5257
                            ],
                            [
                                13.6006,
                                45.5257
                            ],
                            [
                                13.6007,
                                45.5258
                            ],
                            [
                                13.6008,
                                45.5258
                            ],
                            [
                                13.6008,
                                45.5258
                            ],
                            [
                                13.6009,
                                45.5259
                            ],
                            [
                                13.601,
                                45.5259
                            ],
                            [
                                13.6011,
                                45.5259
                            ],
                            [
                                13.6012,
                                45.5259
                            ],
                            [
                                13.6013,
                                45.5259
                            ],
                            [
                                13.6014,
                                45.5259
                            ],
                            [
                                13.6015,
                                45.5258
                            ],
                            [
                                13.6016,
                                45.5258
                            ],
                            [
                                13.6017,
                                45.526
                            ],
                            [
                                13.6018,
                                45.5263
                            ],
                            [
                                13.6019,
                                45.5265
                            ],
                            [
                                13.6021,
                                45.5264
                            ],
                            [
                                13.6021,
                                45.5264
                            ],
                            [
                                13.6021,
                                45.5264
                            ],
                            [
                                13.6021,
                                45.5265
                            ],
                            [
                                13.6021,
                                45.5264
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6021,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6022,
                                45.5265
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6022,
                                45.5266
                            ],
                            [
                                13.6024,
                                45.5269
                            ],
                            [
                                13.6026,
                                45.5272
                            ],
                            [
                                13.6029,
                                45.5276
                            ],
                            [
                                13.603,
                                45.5277
                            ],
                            [
                                13.6031,
                                45.5278
                            ],
                            [
                                13.6031,
                                45.5278
                            ],
                            [
                                13.6031,
                                45.5279
                            ],
                            [
                                13.6032,
                                45.5279
                            ],
                            [
                                13.6037,
                                45.5279
                            ],
                            [
                                13.6037,
                                45.528
                            ],
                            [
                                13.6034,
                                45.5281
                            ],
                            [
                                13.6035,
                                45.5283
                            ],
                            [
                                13.6034,
                                45.5285
                            ],
                            [
                                13.6033,
                                45.5287
                            ],
                            [
                                13.6031,
                                45.5288
                            ],
                            [
                                13.6029,
                                45.5291
                            ],
                            [
                                13.6027,
                                45.5292
                            ],
                            [
                                13.6026,
                                45.5293
                            ],
                            [
                                13.6026,
                                45.5292
                            ],
                            [
                                13.6026,
                                45.5293
                            ],
                            [
                                13.6025,
                                45.5292
                            ],
                            [
                                13.6025,
                                45.5292
                            ],
                            [
                                13.6026,
                                45.5293
                            ],
                            [
                                13.6025,
                                45.5294
                            ],
                            [
                                13.6024,
                                45.5294
                            ],
                            [
                                13.6024,
                                45.5295
                            ],
                            [
                                13.602,
                                45.5293
                            ],
                            [
                                13.602,
                                45.5293
                            ],
                            [
                                13.6023,
                                45.5295
                            ],
                            [
                                13.6022,
                                45.5296
                            ],
                            [
                                13.6022,
                                45.5296
                            ],
                            [
                                13.6022,
                                45.5296
                            ],
                            [
                                13.6022,
                                45.5296
                            ],
                            [
                                13.6017,
                                45.5302
                            ],
                            [
                                13.6017,
                                45.5302
                            ],
                            [
                                13.6016,
                                45.5302
                            ],
                            [
                                13.6017,
                                45.5302
                            ],
                            [
                                13.6015,
                                45.5303
                            ],
                            [
                                13.6012,
                                45.5302
                            ],
                            [
                                13.6012,
                                45.5303
                            ],
                            [
                                13.6015,
                                45.5304
                            ],
                            [
                                13.6016,
                                45.5304
                            ],
                            [
                                13.6016,
                                45.5304
                            ],
                            [
                                13.6015,
                                45.5306
                            ],
                            [
                                13.6014,
                                45.5308
                            ],
                            [
                                13.6014,
                                45.5308
                            ],
                            [
                                13.6013,
                                45.5308
                            ],
                            [
                                13.6012,
                                45.5308
                            ],
                            [
                                13.6012,
                                45.5309
                            ],
                            [
                                13.6011,
                                45.5309
                            ],
                            [
                                13.601,
                                45.531
                            ],
                            [
                                13.601,
                                45.531
                            ],
                            [
                                13.601,
                                45.5311
                            ],
                            [
                                13.6004,
                                45.531
                            ],
                            [
                                13.6004,
                                45.5311
                            ],
                            [
                                13.6007,
                                45.5312
                            ],
                            [
                                13.6008,
                                45.5312
                            ],
                            [
                                13.6008,
                                45.5312
                            ],
                            [
                                13.6007,
                                45.5317
                            ],
                            [
                                13.6008,
                                45.5317
                            ],
                            [
                                13.6008,
                                45.5317
                            ],
                            [
                                13.6008,
                                45.5317
                            ],
                            [
                                13.6008,
                                45.5319
                            ],
                            [
                                13.6008,
                                45.5319
                            ],
                            [
                                13.6008,
                                45.5319
                            ],
                            [
                                13.6007,
                                45.5321
                            ],
                            [
                                13.6007,
                                45.5322
                            ],
                            [
                                13.6007,
                                45.5322
                            ],
                            [
                                13.6007,
                                45.5323
                            ],
                            [
                                13.6007,
                                45.5323
                            ],
                            [
                                13.6007,
                                45.5324
                            ],
                            [
                                13.6006,
                                45.5324
                            ],
                            [
                                13.6006,
                                45.5324
                            ],
                            [
                                13.6006,
                                45.5324
                            ],
                            [
                                13.6008,
                                45.5324
                            ],
                            [
                                13.6008,
                                45.5326
                            ],
                            [
                                13.6008,
                                45.5327
                            ],
                            [
                                13.6008,
                                45.5327
                            ],
                            [
                                13.6008,
                                45.5329
                            ],
                            [
                                13.6009,
                                45.5331
                            ],
                            [
                                13.6009,
                                45.5331
                            ],
                            [
                                13.6009,
                                45.5332
                            ],
                            [
                                13.6011,
                                45.5334
                            ],
                            [
                                13.6012,
                                45.5336
                            ],
                            [
                                13.6014,
                                45.534
                            ],
                            [
                                13.6014,
                                45.5341
                            ],
                            [
                                13.6015,
                                45.5341
                            ],
                            [
                                13.6017,
                                45.5343
                            ],
                            [
                                13.6018,
                                45.5343
                            ],
                            [
                                13.6019,
                                45.5345
                            ],
                            [
                                13.602,
                                45.5346
                            ],
                            [
                                13.6021,
                                45.5348
                            ],
                            [
                                13.6021,
                                45.5351
                            ],
                            [
                                13.6022,
                                45.5353
                            ],
                            [
                                13.6023,
                                45.5354
                            ],
                            [
                                13.6023,
                                45.5356
                            ],
                            [
                                13.6024,
                                45.5357
                            ],
                            [
                                13.6024,
                                45.5359
                            ],
                            [
                                13.6024,
                                45.536
                            ],
                            [
                                13.6023,
                                45.5361
                            ],
                            [
                                13.6022,
                                45.5364
                            ],
                            [
                                13.602,
                                45.5366
                            ],
                            [
                                13.602,
                                45.5367
                            ],
                            [
                                13.602,
                                45.5368
                            ],
                            [
                                13.6019,
                                45.5369
                            ],
                            [
                                13.602,
                                45.537
                            ],
                            [
                                13.603,
                                45.5374
                            ],
                            [
                                13.6034,
                                45.5375
                            ],
                            [
                                13.6041,
                                45.5377
                            ],
                            [
                                13.6045,
                                45.5377
                            ],
                            [
                                13.6056,
                                45.5379
                            ],
                            [
                                13.6058,
                                45.5379
                            ],
                            [
                                13.6061,
                                45.5379
                            ],
                            [
                                13.6072,
                                45.5379
                            ],
                            [
                                13.6073,
                                45.5378
                            ],
                            [
                                13.6075,
                                45.5378
                            ],
                            [
                                13.6077,
                                45.5378
                            ],
                            [
                                13.6079,
                                45.5377
                            ],
                            [
                                13.6082,
                                45.5377
                            ],
                            [
                                13.6084,
                                45.5376
                            ],
                            [
                                13.6086,
                                45.5376
                            ],
                            [
                                13.6091,
                                45.5375
                            ],
                            [
                                13.6095,
                                45.5374
                            ],
                            [
                                13.6099,
                                45.5374
                            ],
                            [
                                13.6107,
                                45.5375
                            ],
                            [
                                13.6108,
                                45.5375
                            ],
                            [
                                13.6112,
                                45.5377
                            ],
                            [
                                13.6115,
                                45.5378
                            ],
                            [
                                13.6118,
                                45.5379
                            ],
                            [
                                13.6118,
                                45.5379
                            ],
                            [
                                13.6119,
                                45.538
                            ],
                            [
                                13.6119,
                                45.538
                            ],
                            [
                                13.6121,
                                45.5384
                            ],
                            [
                                13.6123,
                                45.5385
                            ],
                            [
                                13.6126,
                                45.5387
                            ],
                            [
                                13.6128,
                                45.5389
                            ],
                            [
                                13.6128,
                                45.5391
                            ],
                            [
                                13.6129,
                                45.5394
                            ],
                            [
                                13.6129,
                                45.5395
                            ],
                            [
                                13.6129,
                                45.5395
                            ],
                            [
                                13.613,
                                45.5396
                            ],
                            [
                                13.6131,
                                45.5398
                            ],
                            [
                                13.6135,
                                45.54
                            ],
                            [
                                13.6138,
                                45.54
                            ],
                            [
                                13.6141,
                                45.54
                            ],
                            [
                                13.6145,
                                45.54
                            ],
                            [
                                13.6149,
                                45.5399
                            ],
                            [
                                13.6151,
                                45.5399
                            ],
                            [
                                13.6154,
                                45.5399
                            ],
                            [
                                13.6157,
                                45.5399
                            ],
                            [
                                13.616,
                                45.5426
                            ],
                            [
                                13.6117,
                                45.5424
                            ],
                            [
                                13.5773,
                                45.5355
                            ],
                            [
                                13.5601,
                                45.5321
                            ],
                            [
                                13.5195,
                                45.5133
                            ],
                            [
                                13.5238,
                                45.5116
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 2,
                    "title": "Morje",
                    "note": "morje",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    384658.50435364293,
                                    42357.89116502367
                                ],
                                [
                                    389422.20281469665,
                                    38581.468937805854
                                ],
                                [
                                    389438.0343754572,
                                    38592.306646690704
                                ],
                                [
                                    389485.5287278015,
                                    38624.820008251816
                                ],
                                [
                                    389517.38682654995,
                                    38657.608729359694
                                ],
                                [
                                    389541.23132684955,
                                    38679.422135731205
                                ],
                                [
                                    389549.04917853174,
                                    38679.28465648927
                                ],
                                [
                                    389572.893486524,
                                    38701.0981805129
                                ],
                                [
                                    389588.7244838753,
                                    38711.93626163062
                                ],
                                [
                                    389644.2301684845,
                                    38755.42633025348
                                ],
                                [
                                    389659.8656782635,
                                    38755.15163470339
                                ],
                                [
                                    389682.73339020635,
                                    38721.40080658533
                                ],
                                [
                                    389713.4191922687,
                                    38687.51279278565
                                ],
                                [
                                    389721.2370302273,
                                    38687.375527710654
                                ],
                                [
                                    389744.3004007441,
                                    38664.73788758833
                                ],
                                [
                                    389752.3133240872,
                                    38675.71361300163
                                ],
                                [
                                    389768.5341198066,
                                    38708.778045758605
                                ],
                                [
                                    389784.55974817165,
                                    38730.729566495866
                                ],
                                [
                                    389800.97522228176,
                                    38774.907033305615
                                ],
                                [
                                    389809.1828783462,
                                    38796.995782460086
                                ],
                                [
                                    389817.19552903494,
                                    38807.971588099375
                                ],
                                [
                                    389849.63565356645,
                                    38874.10081972089
                                ],
                                [
                                    389865.8554713422,
                                    38907.16549655143
                                ],
                                [
                                    389874.06274809624,
                                    38929.25432819221
                                ],
                                [
                                    389882.2699708541,
                                    38951.343170333654
                                ],
                                [
                                    389890.2823080473,
                                    38962.31906632427
                                ],
                                [
                                    389898.48943597515,
                                    38984.40792908799
                                ],
                                [
                                    389906.30690043396,
                                    38984.27088810317
                                ],
                                [
                                    389906.50170500134,
                                    38995.38384513557
                                ],
                                [
                                    389914.51394669403,
                                    39006.359771115705
                                ],
                                [
                                    389914.7087380984,
                                    39017.47272852156
                                ],
                                [
                                    389922.9157171983,
                                    39039.561622406356
                                ],
                                [
                                    389930.92787722254,
                                    39050.537568633445
                                ],
                                [
                                    389947.14685334626,
                                    39083.60244942643
                                ],
                                [
                                    389947.14685334626,
                                    39083.60244942643
                                ],
                                [
                                    389963.5603782175,
                                    39127.78033018578
                                ],
                                [
                                    389979.19494743,
                                    39127.50641389564
                                ],
                                [
                                    389979.0002633573,
                                    39116.393454592675
                                ],
                                [
                                    389978.805579622,
                                    39105.280495474115
                                ],
                                [
                                    390002.4521587301,
                                    39115.98265314475
                                ],
                                [
                                    390002.84144418256,
                                    39138.20857197512
                                ],
                                [
                                    389995.0241733965,
                                    39138.3454960417
                                ],
                                [
                                    389995.2188304671,
                                    39149.458455727436
                                ],
                                [
                                    389995.4134878747,
                                    39160.57141559385
                                ],
                                [
                                    389995.8028037021,
                                    39182.797335878946
                                ],
                                [
                                    389996.58143940393,
                                    39227.249178655446
                                ],
                                [
                                    389997.360080502,
                                    39271.701024368405
                                ],
                                [
                                    389997.5547416197,
                                    39282.81398625672
                                ],
                                [
                                    390005.9557763651,
                                    39316.01594907418
                                ],
                                [
                                    389998.1387269963,
                                    39316.15287302155
                                ],
                                [
                                    389959.24821189104,
                                    39327.950601363555
                                ],
                                [
                                    389967.8441220559,
                                    39372.265480957925
                                ],
                                [
                                    389968.62300211453,
                                    39416.71733610425
                                ],
                                [
                                    389969.20716570073,
                                    39450.05622939207
                                ],
                                [
                                    389970.95967467607,
                                    39550.07291917037
                                ],
                                [
                                    389972.7122109763,
                                    39650.08962382749
                                ],
                                [
                                    389974.27004396,
                                    39738.99337378796
                                ],
                                [
                                    389944.3674592681,
                                    39817.33211218659
                                ],
                                [
                                    389899.2227547937,
                                    39918.17106917966
                                ],
                                [
                                    389884.5646648494,
                                    39974.0100819692
                                ],
                                [
                                    389869.32206266833,
                                    39996.51021651551
                                ],
                                [
                                    389854.4694939569,
                                    40041.23633894045
                                ],
                                [
                                    389816.75396544364,
                                    40119.71290015988
                                ],
                                [
                                    389761.0659529616,
                                    40065.10846483614
                                ],
                                [
                                    389753.4449728144,
                                    40076.358684195206
                                ],
                                [
                                    389745.62886471796,
                                    40076.4959386047
                                ],
                                [
                                    389722.5709357887,
                                    40099.13371008262
                                ],
                                [
                                    389684.2716053948,
                                    40144.2721758252
                                ],
                                [
                                    389669.0301485433,
                                    40166.77282144874
                                ],
                                [
                                    389653.5934786872,
                                    40178.160530269146
                                ],
                                [
                                    389646.16817345266,
                                    40200.52386415657
                                ],
                                [
                                    389646.16817345266,
                                    40200.52386415657
                                ],
                                [
                                    389646.36351307406,
                                    40211.63684093114
                                ],
                                [
                                    389663.1672757033,
                                    40278.03995353449
                                ],
                                [
                                    389671.959640327,
                                    40333.467484436
                                ],
                                [
                                    389688.17704418924,
                                    40366.53172861505
                                ],
                                [
                                    389688.17704418924,
                                    40366.53172861505
                                ],
                                [
                                    389688.3723196802,
                                    40377.64470818173
                                ],
                                [
                                    389712.4052266879,
                                    40410.57168102078
                                ],
                                [
                                    389689.3487022083,
                                    40433.20960877184
                                ],
                                [
                                    389643.2361557372,
                                    40478.48572903033
                                ],
                                [
                                    389620.1801337474,
                                    40501.12392153777
                                ],
                                [
                                    389597.31972557923,
                                    40534.87518434506
                                ],
                                [
                                    389543.5886632977,
                                    40591.40251111332
                                ],
                                [
                                    389497.4783510268,
                                    40636.679750151
                                ],
                                [
                                    389436.1294716691,
                                    40704.45860776957
                                ],
                                [
                                    389397.64024377975,
                                    40738.485974147916
                                ],
                                [
                                    389390.02077905013,
                                    40749.73667095043
                                ],
                                [
                                    389366.9666840029,
                                    40772.37583491765
                                ],
                                [
                                    389414.64132806484,
                                    40816.00148169696
                                ],
                                [
                                    389462.31531332724,
                                    40859.627482223324
                                ],
                                [
                                    389501.9779186824,
                                    40892.2784235701
                                ],
                                [
                                    389549.65072336205,
                                    40935.90507236961
                                ],
                                [
                                    389581.8883973107,
                                    40990.920010090806
                                ],
                                [
                                    389566.4539811271,
                                    41002.30798435677
                                ],
                                [
                                    389551.4107372393,
                                    41035.92197803501
                                ],
                                [
                                    389544.1825385764,
                                    41069.39847618248
                                ],
                                [
                                    389544.57368621335,
                                    41091.624458324164
                                ],
                                [
                                    389544.7692605398,
                                    41102.73744967021
                                ],
                                [
                                    389552.779655885,
                                    41113.71291493997
                                ],
                                [
                                    389560.98557154584,
                                    41135.801382055506
                                ],
                                [
                                    389568.99589870416,
                                    41146.77686738502
                                ],
                                [
                                    389585.01647099643,
                                    41168.72786784079
                                ],
                                [
                                    389625.06742324703,
                                    41223.605542818084
                                ],
                                [
                                    389640.8922001404,
                                    41234.44368851744
                                ],
                                [
                                    389656.7169220223,
                                    41245.28187336773
                                ],
                                [
                                    389696.37614445615,
                                    41277.934004025534
                                ],
                                [
                                    389712.20066012244,
                                    41288.77232601028
                                ],
                                [
                                    389790.93210832786,
                                    41320.73853214085
                                ],
                                [
                                    389814.570892617,
                                    41331.43988376856
                                ],
                                [
                                    389838.0145246546,
                                    41331.028327562846
                                ],
                                [
                                    389838.0145246546,
                                    41331.028327562846
                                ],
                                [
                                    389837.6243865087,
                                    41308.80233676918
                                ],
                                [
                                    389845.6340132796,
                                    41319.77816613298
                                ],
                                [
                                    389845.43895821867,
                                    41308.66517082136
                                ],
                                [
                                    389861.263129029,
                                    41319.50386345573
                                ],
                                [
                                    389908.1504764083,
                                    41318.68118904345
                                ],
                                [
                                    389978.67631791095,
                                    41328.56083012186
                                ],
                                [
                                    390017.9437897605,
                                    41338.98896974046
                                ],
                                [
                                    390041.3873806938,
                                    41338.57817283645
                                ],
                                [
                                    390041.3873806938,
                                    41338.57817283645
                                ],
                                [
                                    390049.00721520075,
                                    41327.32826412283
                                ],
                                [
                                    390056.82175937126,
                                    41327.19136101846
                                ],
                                [
                                    390064.63630354713,
                                    41327.054467646405
                                ],
                                [
                                    390072.4508477285,
                                    41326.917584007606
                                ],
                                [
                                    390072.4508477285,
                                    41326.917584007606
                                ],
                                [
                                    390080.2653919155,
                                    41326.78071010485
                                ],
                                [
                                    390088.0799361078,
                                    41326.643845937215
                                ],
                                [
                                    390095.8944803055,
                                    41326.50699150283
                                ],
                                [
                                    390103.9036234219,
                                    41337.48314273637
                                ],
                                [
                                    390103.7090245086,
                                    41326.370146801695
                                ],
                                [
                                    390111.5235687172,
                                    41326.23331183661
                                ],
                                [
                                    390111.32898398384,
                                    41315.120316077024
                                ],
                                [
                                    390118.94897148764,
                                    41303.870495254174
                                ],
                                [
                                    390118.94897148764,
                                    41303.870495254174
                                ],
                                [
                                    390142.0036301829,
                                    41281.23408725858
                                ],
                                [
                                    390142.0036301829,
                                    41281.23408725858
                                ],
                                [
                                    390149.81822979084,
                                    41281.097300933674
                                ],
                                [
                                    390158.0218310701,
                                    41303.18651503511
                                ],
                                [
                                    390150.2072591428,
                                    41303.323291609995
                                ],
                                [
                                    390104.2928222595,
                                    41359.70913515799
                                ],
                                [
                                    390088.85844452796,
                                    41371.09583071526
                                ],
                                [
                                    390097.06216189865,
                                    41393.18496982008
                                ],
                                [
                                    390113.08025871275,
                                    41415.13728452008
                                ],
                                [
                                    390121.0892661037,
                                    41426.11345677078
                                ],
                                [
                                    390121.0892661037,
                                    41426.11345677078
                                ],
                                [
                                    390121.28384036274,
                                    41437.22645437438
                                ],
                                [
                                    390129.0982461501,
                                    41437.08963895496
                                ],
                                [
                                    390145.50519202626,
                                    41481.26802966278
                                ],
                                [
                                    390145.50519202626,
                                    41481.26802966278
                                ],
                                [
                                    390145.50519202626,
                                    41481.26802966278
                                ],
                                [
                                    390145.50519202626,
                                    41481.26802966278
                                ],
                                [
                                    390145.50519202626,
                                    41481.26802966278
                                ],
                                [
                                    390162.1064298919,
                                    41536.5594616672
                                ],
                                [
                                    390169.92071111564,
                                    41536.42269498762
                                ],
                                [
                                    390178.1239541278,
                                    41558.511937215924
                                ],
                                [
                                    390170.30970058567,
                                    41558.64869414363
                                ],
                                [
                                    390170.30970058567,
                                    41558.64869414363
                                ],
                                [
                                    390178.5129172575,
                                    41580.737937123515
                                ],
                                [
                                    390178.70739932754,
                                    41591.85093735438
                                ],
                                [
                                    390178.70739932754,
                                    41591.85093735438
                                ],
                                [
                                    390186.5216113443,
                                    41591.71419018321
                                ],
                                [
                                    390187.4939575262,
                                    41647.279194124974
                                ],
                                [
                                    390189.04972892476,
                                    41736.1832099827
                                ],
                                [
                                    390196.86376097734,
                                    41736.04647264816
                                ],
                                [
                                    390197.05822007323,
                                    41747.159475464374
                                ],
                                [
                                    390197.447139275,
                                    41769.38548164815
                                ],
                                [
                                    390197.8360598234,
                                    41791.611488567665
                                ],
                                [
                                    390198.0305206026,
                                    41802.724492303096
                                ],
                                [
                                    390198.0305206026,
                                    41802.724492303096
                                ],
                                [
                                    390198.0305206026,
                                    41802.724492303096
                                ],
                                [
                                    390198.0305206026,
                                    41802.724492303096
                                ],
                                [
                                    390206.6222607031,
                                    41847.03978155833
                                ],
                                [
                                    390198.80836708576,
                                    41847.176509080455
                                ],
                                [
                                    390198.80836708576,
                                    41847.176509080455
                                ],
                                [
                                    390206.6222607031,
                                    41847.03978155833
                                ],
                                [
                                    390206.8167093214,
                                    41858.152786221355
                                ],
                                [
                                    390183.1805798677,
                                    41847.449993330985
                                ],
                                [
                                    390182.9860900535,
                                    41836.33698887564
                                ],
                                [
                                    390183.1805798677,
                                    41847.449993330985
                                ],
                                [
                                    390167.3582751691,
                                    41836.61051207781
                                ],
                                [
                                    390167.3582751691,
                                    41836.61051207781
                                ],
                                [
                                    390159.5443677351,
                                    41836.74728828203
                                ],
                                [
                                    390159.5443677351,
                                    41836.74728828203
                                ],
                                [
                                    390159.5443677351,
                                    41836.74728828203
                                ],
                                [
                                    390167.3582751691,
                                    41836.61051207781
                                ],
                                [
                                    390183.1805798677,
                                    41847.449993330985
                                ],
                                [
                                    390183.1805798677,
                                    41847.449993330985
                                ],
                                [
                                    390183.1805798677,
                                    41847.449993330985
                                ],
                                [
                                    390206.8167093214,
                                    41858.152786221355
                                ],
                                [
                                    390206.8167093214,
                                    41858.152786221355
                                ],
                                [
                                    390191.57790340396,
                                    41880.65226082783
                                ],
                                [
                                    390176.1447042675,
                                    41892.038769680075
                                ],
                                [
                                    390160.7115608671,
                                    41903.42531762272
                                ],
                                [
                                    390153.0922837157,
                                    41914.67510903627
                                ],
                                [
                                    390130.0400306928,
                                    41937.311536644585
                                ],
                                [
                                    390114.60708252667,
                                    41948.69820202328
                                ],
                                [
                                    390106.98794519977,
                                    41959.94805249944
                                ],
                                [
                                    390106.98794519977,
                                    41959.94805249944
                                ],
                                [
                                    390107.1825771622,
                                    41971.061058897525
                                ],
                                [
                                    390075.53823781945,
                                    41949.38252068777
                                ],
                                [
                                    390075.7329248227,
                                    41960.49552686885
                                ],
                                [
                                    390099.3688359043,
                                    41971.19791288115
                                ],
                                [
                                    390099.5634820481,
                                    41982.31091945153
                                ],
                                [
                                    390092.1390756278,
                                    42004.67379684374
                                ],
                                [
                                    390092.72305963654,
                                    42038.01281874161
                                ],
                                [
                                    390093.1123839939,
                                    42060.23883425817
                                ],
                                [
                                    390101.3153125057,
                                    42082.32798687089
                                ],
                                [
                                    390117.5263846175,
                                    42115.393314623274
                                ],
                                [
                                    390125.9237738863,
                                    42148.5955077121
                                ],
                                [
                                    390141.74539572216,
                                    42159.434877688065
                                ],
                                [
                                    390165.57499607926,
                                    42181.25051105674
                                ],
                                [
                                    390142.5237283331,
                                    42203.886917728
                                ],
                                [
                                    390142.71831232787,
                                    42214.99992819689
                                ],
                                [
                                    390143.10748132796,
                                    42237.22594968602
                                ],
                                [
                                    390143.3020663331,
                                    42248.338960706256
                                ],
                                [
                                    390135.4886711725,
                                    42248.475775554776
                                ],
                                [
                                    390135.4886711725,
                                    42248.475775554776
                                ],
                                [
                                    390135.4886711725,
                                    42248.475775554776
                                ],
                                [
                                    390119.8618808678,
                                    42248.74943445716
                                ],
                                [
                                    390111.8538453383,
                                    42237.77326752059
                                ],
                                [
                                    390111.8538453383,
                                    42237.77326752059
                                ],
                                [
                                    390104.0404363548,
                                    42237.91012131609
                                ],
                                [
                                    390104.23509058537,
                                    42249.02313229628
                                ],
                                [
                                    390112.04848572385,
                                    42248.88627850916
                                ],
                                [
                                    390112.04848572385,
                                    42248.88627850916
                                ],
                                [
                                    390112.04848572385,
                                    42248.88627850916
                                ],
                                [
                                    390135.4886711725,
                                    42248.475775554776
                                ],
                                [
                                    390135.68327035976,
                                    42259.58878675196
                                ],
                                [
                                    390135.4886711725,
                                    42248.475775554776
                                ],
                                [
                                    390143.49665167526,
                                    42259.451971910894
                                ],
                                [
                                    390143.88582336984,
                                    42281.67799486872
                                ],
                                [
                                    390144.2749964117,
                                    42303.90401856229
                                ],
                                [
                                    390105.0137108771,
                                    42293.47517805733
                                ],
                                [
                                    390105.0137108771,
                                    42293.47517805733
                                ],
                                [
                                    390105.0137108771,
                                    42293.47517805733
                                ],
                                [
                                    390073.56564094144,
                                    42282.90967873577
                                ],
                                [
                                    390073.56564094144,
                                    42282.90967873577
                                ],
                                [
                                    390065.75228736596,
                                    42283.04658117052
                                ],
                                [
                                    390057.938933796,
                                    42283.183493338525
                                ],
                                [
                                    390057.938933796,
                                    42283.183493338525
                                ],
                                [
                                    390065.75228736596,
                                    42283.04658117052
                                ],
                                [
                                    390065.75228736596,
                                    42283.04658117052
                                ],
                                [
                                    390073.56564094144,
                                    42282.90967873577
                                ],
                                [
                                    390105.0137108771,
                                    42293.47517805733
                                ],
                                [
                                    390097.20037112467,
                                    42293.61204154603
                                ],
                                [
                                    390105.0137108771,
                                    42293.47517805733
                                ],
                                [
                                    390144.2749964117,
                                    42303.90401856229
                                ],
                                [
                                    390144.2749964117,
                                    42303.90401856229
                                ],
                                [
                                    390136.6562713481,
                                    42315.15384548623
                                ],
                                [
                                    390136.6562713481,
                                    42315.15384548623
                                ],
                                [
                                    390136.85087255633,
                                    42326.26685778424
                                ],
                                [
                                    390136.85087255633,
                                    42326.26685778424
                                ],
                                [
                                    390121.22427608387,
                                    42326.5405165758
                                ],
                                [
                                    390121.4189053194,
                                    42337.65352904238
                                ],
                                [
                                    390129.2321897076,
                                    42337.51669478789
                                ],
                                [
                                    390129.2321897076,
                                    42337.51669478789
                                ],
                                [
                                    390121.61353489186,
                                    42348.7665416915
                                ],
                                [
                                    390121.61353489186,
                                    42348.7665416915
                                ],
                                [
                                    390082.35248346167,
                                    42338.3378463313
                                ],
                                [
                                    390082.35248346167,
                                    42338.3378463313
                                ],
                                [
                                    390082.35248346167,
                                    42338.3378463313
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390019.4565906668,
                                    42317.207235633396
                                ],
                                [
                                    390019.65139955364,
                                    42328.32024781313
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390035.2779958819,
                                    42328.046335930005
                                ],
                                [
                                    390082.5471822605,
                                    42349.45085894223
                                ],
                                [
                                    390082.5471822605,
                                    42349.45085894223
                                ],
                                [
                                    390082.5471822605,
                                    42349.45085894223
                                ],
                                [
                                    390121.8081648012,
                                    42359.87955452595
                                ],
                                [
                                    390106.3763093596,
                                    42371.2662652079
                                ],
                                [
                                    390106.5709676334,
                                    42382.3792783916
                                ],
                                [
                                    390098.95241109934,
                                    42393.629155178554
                                ],
                                [
                                    390091.3338825983,
                                    42404.87904186919
                                ],
                                [
                                    390083.7153821308,
                                    42416.12893845979
                                ],
                                [
                                    390076.0969096968,
                                    42427.37884495221
                                ],
                                [
                                    390075.90219469345,
                                    42416.265831065364
                                ],
                                [
                                    390076.0969096968,
                                    42427.37884495221
                                ],
                                [
                                    390076.0969096968,
                                    42427.37884495221
                                ],
                                [
                                    390076.0969096968,
                                    42427.37884495221
                                ],
                                [
                                    390068.4784652964,
                                    42438.628761348315
                                ],
                                [
                                    390068.4784652964,
                                    42438.628761348315
                                ],
                                [
                                    390060.665305561,
                                    42438.76567340642
                                ],
                                [
                                    390053.04690304515,
                                    42450.01560943108
                                ],
                                [
                                    390045.2337571664,
                                    42450.15254094917
                                ],
                                [
                                    390037.42061129323,
                                    42450.28948220145
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390028.4386779804,
                                    42383.74835069664
                                ],
                                [
                                    390028.4386779804,
                                    42383.74835069664
                                ],
                                [
                                    390020.6254490457,
                                    42383.88531146571
                                ],
                                [
                                    390020.23582823726,
                                    42361.65928545501
                                ],
                                [
                                    390020.23582823726,
                                    42361.65928545501
                                ],
                                [
                                    390020.23582823726,
                                    42361.65928545501
                                ],
                                [
                                    390012.4225716174,
                                    42361.7962559741
                                ],
                                [
                                    390012.6173956983,
                                    42372.90926888026
                                ],
                                [
                                    390020.43063847284,
                                    42372.772298368625
                                ],
                                [
                                    390020.6254490457,
                                    42383.88531146571
                                ],
                                [
                                    390020.6254490457,
                                    42383.88531146571
                                ],
                                [
                                    390020.6254490457,
                                    42383.88531146571
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390029.0230701857,
                                    42417.08739111666
                                ],
                                [
                                    390037.42061129323,
                                    42450.28948220145
                                ],
                                [
                                    390029.6074654256,
                                    42450.42643318977
                                ],
                                [
                                    390029.6074654256,
                                    42450.42643318977
                                ],
                                [
                                    390013.9811737072,
                                    42450.700364366174
                                ],
                                [
                                    390006.16802785627,
                                    42450.837344556116
                                ],
                                [
                                    389943.8578126378,
                                    42463.046550815925
                                ],
                                [
                                    389873.73470157693,
                                    42475.39352578297
                                ],
                                [
                                    389857.71825774614,
                                    42453.44181768224
                                ],
                                [
                                    389865.5314034915,
                                    42453.30465254001
                                ],
                                [
                                    389857.5231543941,
                                    42442.32880364824
                                ],
                                [
                                    389857.5231543941,
                                    42442.32880364824
                                ],
                                [
                                    389841.5065741566,
                                    42420.377135664225
                                ],
                                [
                                    389841.3114441267,
                                    42409.264122198336
                                ],
                                [
                                    389841.3114441267,
                                    42409.264122198336
                                ],
                                [
                                    389841.3114441267,
                                    42409.264122198336
                                ],
                                [
                                    389825.29472748324,
                                    42387.3124943329
                                ],
                                [
                                    389825.0995707758,
                                    42376.19948143326
                                ],
                                [
                                    389817.0911579253,
                                    42365.223682593554
                                ],
                                [
                                    389809.27790144994,
                                    42365.36090620421
                                ],
                                [
                                    389833.6933868916,
                                    42420.51433003321
                                ],
                                [
                                    389857.71825774614,
                                    42453.44181768224
                                ],
                                [
                                    389849.9051120066,
                                    42453.57899255771
                                ],
                                [
                                    389857.71825774614,
                                    42453.44181768224
                                ],
                                [
                                    389857.71825774614,
                                    42453.44181768224
                                ],
                                [
                                    389865.72649333556,
                                    42464.41766676586
                                ],
                                [
                                    389858.10846546316,
                                    42475.66784630064
                                ],
                                [
                                    389850.2953474148,
                                    42475.80502116028
                                ],
                                [
                                    389850.10022954183,
                                    42464.692006765865
                                ],
                                [
                                    389842.2870976534,
                                    42464.82919136807
                                ],
                                [
                                    389842.2870976534,
                                    42464.82919136807
                                ],
                                [
                                    389826.6608338932,
                                    42465.10358977504
                                ],
                                [
                                    389811.0345701553,
                                    42465.378027119674
                                ],
                                [
                                    389771.9689109081,
                                    42466.064290830866
                                ],
                                [
                                    389771.9689109081,
                                    42466.064290830866
                                ],
                                [
                                    389764.1557790754,
                                    42466.20157277584
                                ],
                                [
                                    389764.1557790754,
                                    42466.20157277584
                                ],
                                [
                                    389763.96050923894,
                                    42455.0885586543
                                ],
                                [
                                    389748.1389207094,
                                    42444.2501378404
                                ],
                                [
                                    389747.9436238578,
                                    42433.13712409977
                                ],
                                [
                                    389740.1304505052,
                                    42433.27443527151
                                ],
                                [
                                    389740.1304505052,
                                    42433.27443527151
                                ],
                                [
                                    389732.1219529535,
                                    42422.2987426389
                                ],
                                [
                                    389661.607819995,
                                    42412.42205562536
                                ],
                                [
                                    389638.16821706493,
                                    42412.83433962148
                                ],
                                [
                                    389614.7286141847,
                                    42413.246711228974
                                ],
                                [
                                    389591.093438608,
                                    42402.54615741409
                                ],
                                [
                                    389567.653794292,
                                    42402.95870426297
                                ],
                                [
                                    389567.653794292,
                                    42402.95870426297
                                ],
                                [
                                    389567.653794292,
                                    42402.95870426297
                                ],
                                [
                                    389567.653794292,
                                    42402.95870426297
                                ],
                                [
                                    389567.653794292,
                                    42402.95870426297
                                ],
                                [
                                    389552.02736477565,
                                    42403.233784166165
                                ],
                                [
                                    389544.4098058458,
                                    42414.484351702966
                                ],
                                [
                                    389536.7922749512,
                                    42425.734929138795
                                ],
                                [
                                    389521.1659008616,
                                    42426.01008688565
                                ],
                                [
                                    389466.4735917243,
                                    42426.97344563063
                                ],
                                [
                                    389466.4735917243,
                                    42426.97344563063
                                ],
                                [
                                    389443.03403074923,
                                    42427.38645967841
                                ],
                                [
                                    389435.2208437686,
                                    42427.52415049635
                                ],
                                [
                                    389403.96809590247,
                                    42428.075011111796
                                ],
                                [
                                    389373.1072706632,
                                    42450.852054010145
                                ],
                                [
                                    389365.2941114242,
                                    42450.989832421765
                                ],
                                [
                                    389349.6677929628,
                                    42451.26541844662
                                ],
                                [
                                    389349.6677929628,
                                    42451.26541844662
                                ],
                                [
                                    389349.4717899877,
                                    42440.15240511205
                                ],
                                [
                                    389341.6586169199,
                                    42440.2902127346
                                ],
                                [
                                    389341.8546337406,
                                    42451.40322606079
                                ],
                                [
                                    389341.8546337406,
                                    42451.40322606079
                                ],
                                [
                                    389318.61121480406,
                                    42462.92972079571
                                ],
                                [
                                    389264.5076663276,
                                    42497.233892412856
                                ],
                                [
                                    389248.88145877694,
                                    42497.50973146688
                                ],
                                [
                                    389225.63837369607,
                                    42509.03657718096
                                ],
                                [
                                    389202.3953720798,
                                    42520.563510641456
                                ],
                                [
                                    389179.1524539284,
                                    42532.09053184558
                                ],
                                [
                                    389179.1524539284,
                                    42532.09053184558
                                ],
                                [
                                    389171.3393917493,
                                    42532.22855355777
                                ],
                                [
                                    389171.3393917493,
                                    42532.22855355777
                                ],
                                [
                                    389171.3393917493,
                                    42532.22855355777
                                ],
                                [
                                    389171.53571589163,
                                    42543.341568176635
                                ],
                                [
                                    389163.919005892,
                                    42554.592614410445
                                ],
                                [
                                    389156.10597141576,
                                    42554.730655577965
                                ],
                                [
                                    389148.4893033047,
                                    42565.981721443124
                                ],
                                [
                                    389133.05965646316,
                                    42577.370867559686
                                ],
                                [
                                    389117.6300653677,
                                    42588.76005276758
                                ],
                                [
                                    389110.01350907166,
                                    42600.01116778981
                                ],
                                [
                                    389086.9675292419,
                                    42622.65155626461
                                ],
                                [
                                    389079.3510709103,
                                    42633.9027107181
                                ],
                                [
                                    389063.9217169753,
                                    42645.29203298781
                                ],
                                [
                                    389048.4924187871,
                                    42656.68139434606
                                ],
                                [
                                    389033.063176346,
                                    42668.07079479378
                                ],
                                [
                                    389017.6339896518,
                                    42679.46023433097
                                ],
                                [
                                    388994.3919904992,
                                    42690.98795844894
                                ],
                                [
                                    388940.2921470892,
                                    42725.29500084929
                                ],
                                [
                                    388917.0504540838,
                                    42736.82301755529
                                ],
                                [
                                    388917.0504540838,
                                    42736.82301755529
                                ],
                                [
                                    388917.0504540838,
                                    42736.82301755529
                                ],
                                [
                                    388909.43444235605,
                                    42748.07438774221
                                ],
                                [
                                    388901.62164344883,
                                    42748.21275000647
                                ],
                                [
                                    388901.62164344883,
                                    42748.21275000647
                                ],
                                [
                                    388901.62164344883,
                                    42748.21275000647
                                ],
                                [
                                    388885.7992030812,
                                    42737.37648611516
                                ],
                                [
                                    388885.7992030812,
                                    42737.37648611516
                                ],
                                [
                                    388901.8184586672,
                                    42759.325767830946
                                ],
                                [
                                    388894.0056736119,
                                    42759.46413982194
                                ],
                                [
                                    388878.5769606164,
                                    42770.85393098835
                                ],
                                [
                                    388878.5769606164,
                                    42770.85393098835
                                ],
                                [
                                    388862.7545334476,
                                    42760.01772513054
                                ],
                                [
                                    388854.9417484206,
                                    42760.15614579152
                                ],
                                [
                                    388831.5033933736,
                                    42760.57146618888
                                ],
                                [
                                    388808.06503837754,
                                    42760.98687419295
                                ],
                                [
                                    388784.62668343226,
                                    42761.402369807474
                                ],
                                [
                                    388784.42966051924,
                                    42750.289352105
                                ],
                                [
                                    388776.6168617026,
                                    42750.42787011899
                                ],
                                [
                                    388776.6168617026,
                                    42750.42787011899
                                ],
                                [
                                    388776.6168617026,
                                    42750.42787011899
                                ],
                                [
                                    388776.6168617026,
                                    42750.42787011899
                                ],
                                [
                                    388713.91732418357,
                                    42740.42334722914
                                ],
                                [
                                    388721.13873882114,
                                    42706.945700066164
                                ],
                                [
                                    388705.5130305138,
                                    42707.22290164512
                                ],
                                [
                                    388697.5030028522,
                                    42696.248500338756
                                ],
                                [
                                    388681.8772668862,
                                    42696.52576033957
                                ],
                                [
                                    388666.054302383,
                                    42685.690042796545
                                ],
                                [
                                    388658.0441785088,
                                    42674.71569058485
                                ],
                                [
                                    388642.6156569718,
                                    42686.106064237654
                                ],
                                [
                                    388626.7925959433,
                                    42675.270444277674
                                ],
                                [
                                    388594.7516055472,
                                    42631.373290648684
                                ],
                                [
                                    388586.74128958565,
                                    42620.39902707562
                                ],
                                [
                                    388594.3569036362,
                                    42609.14726021327
                                ],
                                [
                                    388586.54392495484,
                                    42609.286011958495
                                ],
                                [
                                    388578.9283247561,
                                    42620.537788547575
                                ],
                                [
                                    388562.7101776324,
                                    42587.47629596107
                                ],
                                [
                                    388570.3257926907,
                                    42576.22450044565
                                ],
                                [
                                    388578.1388128986,
                                    42576.08572920784
                                ],
                                [
                                    388578.1388128986,
                                    42576.08572920784
                                ],
                                [
                                    388578.1388128986,
                                    42576.08572920784
                                ],
                                [
                                    388562.1179632256,
                                    42554.13725287933
                                ],
                                [
                                    388562.1179632256,
                                    42554.13725287933
                                ],
                                [
                                    388506.8341260295,
                                    42521.76995109953
                                ],
                                [
                                    388499.2185508454,
                                    42533.021823551506
                                ],
                                [
                                    388475.9768803389,
                                    42544.55147231929
                                ],
                                [
                                    388429.88907043997,
                                    42589.837061723694
                                ],
                                [
                                    388399.23013523757,
                                    42623.731989093125
                                ],
                                [
                                    388391.4171705438,
                                    42623.87098418921
                                ],
                                [
                                    388391.8125931347,
                                    42646.097014575265
                                ],
                                [
                                    388391.8125931347,
                                    42646.097014575265
                                ],
                                [
                                    388392.0103049433,
                                    42657.210030041635
                                ],
                                [
                                    388376.7799386781,
                                    42679.714080844074
                                ],
                                [
                                    388361.35191601166,
                                    42691.10515508521
                                ],
                                [
                                    388346.12174569233,
                                    42713.60928474832
                                ],
                                [
                                    388338.5067025936,
                                    42724.86136443261
                                ],
                                [
                                    388330.8916875354,
                                    42736.11345401965
                                ],
                                [
                                    388330.8916875354,
                                    42736.11345401965
                                ],
                                [
                                    388315.46388818906,
                                    42747.50464585889
                                ],
                                [
                                    388300.2340259807,
                                    42770.00889399275
                                ],
                                [
                                    388300.03614459356,
                                    42758.895876789466
                                ],
                                [
                                    388292.2233461283,
                                    42759.03499833867
                                ],
                                [
                                    388276.2019043898,
                                    42737.087236830965
                                ],
                                [
                                    388276.39982663095,
                                    42748.200253642164
                                ],
                                [
                                    388284.4105476687,
                                    42759.17412962206
                                ],
                                [
                                    388261.36805390497,
                                    42781.81761638541
                                ],
                                [
                                    388253.3573183527,
                                    42770.84376925323
                                ],
                                [
                                    388253.55528316076,
                                    42781.956786588766
                                ],
                                [
                                    388253.55528316076,
                                    42781.956786588766
                                ],
                                [
                                    388238.32572771993,
                                    42804.46119139623
                                ],
                                [
                                    388230.31497765315,
                                    42793.487373108976
                                ],
                                [
                                    388222.7002416575,
                                    42804.73959991336
                                ],
                                [
                                    388230.5129846859,
                                    42804.60039078724
                                ],
                                [
                                    388192.2415780897,
                                    42849.748606153764
                                ],
                                [
                                    388192.2415780897,
                                    42849.748606153764
                                ],
                                [
                                    388184.6269823018,
                                    42861.00088246912
                                ],
                                [
                                    388184.6269823018,
                                    42861.00088246912
                                ],
                                [
                                    388184.6269823018,
                                    42861.00088246912
                                ],
                                [
                                    388177.40862761467,
                                    42894.47920667939
                                ],
                                [
                                    388177.40862761467,
                                    42894.47920667939
                                ],
                                [
                                    388177.40862761467,
                                    42894.47920667939
                                ],
                                [
                                    388177.40862761467,
                                    42894.47920667939
                                ],
                                [
                                    388170.5866032799,
                                    42950.18358203862
                                ],
                                [
                                    388170.5866032799,
                                    42950.18358203862
                                ],
                                [
                                    388155.95223225426,
                                    43006.0272682216
                                ],
                                [
                                    388149.1305712528,
                                    43061.731681741774
                                ],
                                [
                                    388141.9126920566,
                                    43095.21006425284
                                ],
                                [
                                    388126.2879261766,
                                    43095.48872544337
                                ],
                                [
                                    388126.2879261766,
                                    43095.48872544337
                                ],
                                [
                                    388126.2879261766,
                                    43095.48872544337
                                ],
                                [
                                    388111.257874866,
                                    43129.106493615545
                                ],
                                [
                                    388103.8420392615,
                                    43151.47190452181
                                ],
                                [
                                    388081.3965763918,
                                    43207.455175544135
                                ],
                                [
                                    388081.59487305087,
                                    43218.56819984224
                                ],
                                [
                                    388066.16873659956,
                                    43229.96004107036
                                ],
                                [
                                    388050.94100898213,
                                    43252.46494620014
                                ],
                                [
                                    388043.5255548516,
                                    43274.83043879084
                                ],
                                [
                                    388020.882710988,
                                    43319.70092685707
                                ],
                                [
                                    388005.853815917,
                                    43353.318977917545
                                ],
                                [
                                    387998.83556740626,
                                    43397.91058613639
                                ],
                                [
                                    387999.6293887389,
                                    43442.36269652564
                                ],
                                [
                                    388008.6320015184,
                                    43508.90136696119
                                ],
                                [
                                    388017.03916470066,
                                    43542.10096411221
                                ],
                                [
                                    388025.0494113846,
                                    43553.074512690306
                                ],
                                [
                                    388025.0494113846,
                                    43553.074512690306
                                ],
                                [
                                    388040.87143198325,
                                    43563.908609534614
                                ],
                                [
                                    388048.6832332506,
                                    43563.76915760245
                                ],
                                [
                                    388048.6832332506,
                                    43563.76915760245
                                ],
                                [
                                    388048.8816101304,
                                    43574.88218772132
                                ],
                                [
                                    388048.8816101304,
                                    43574.88218772132
                                ],
                                [
                                    388048.8816101304,
                                    43574.88218772132
                                ],
                                [
                                    388049.0799873536,
                                    43585.99521802645
                                ],
                                [
                                    388041.2682137826,
                                    43586.13466994278
                                ],
                                [
                                    388041.4666051972,
                                    43597.24770041928
                                ],
                                [
                                    388041.4666051972,
                                    43597.24770041928
                                ],
                                [
                                    388041.4666051972,
                                    43597.24770041928
                                ],
                                [
                                    388041.4666051972,
                                    43597.24770041928
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388041.664996955,
                                    43608.36073108204
                                ],
                                [
                                    388042.26017428807,
                                    43641.69982416369
                                ],
                                [
                                    388042.26017428807,
                                    43641.69982416369
                                ],
                                [
                                    388042.4585674189,
                                    43652.8128555594
                                ],
                                [
                                    388042.8553547104,
                                    43675.03891889844
                                ],
                                [
                                    388043.053748871,
                                    43686.15195084177
                                ],
                                [
                                    388043.4505382221,
                                    43708.37801527977
                                ],
                                [
                                    388060.26399081555,
                                    43774.77731917519
                                ],
                                [
                                    388068.2738846794,
                                    43785.750920485705
                                ],
                                [
                                    388068.2738846794,
                                    43785.750920485705
                                ],
                                [
                                    388068.2738846794,
                                    43785.750920485705
                                ],
                                [
                                    388068.4722407267,
                                    43796.86395428609
                                ],
                                [
                                    388076.87877985,
                                    43830.06363425776
                                ],
                                [
                                    388077.07712342124,
                                    43841.176668801345
                                ],
                                [
                                    388077.07712342124,
                                    43841.176668801345
                                ],
                                [
                                    388077.07712342124,
                                    43841.176668801345
                                ],
                                [
                                    388077.07712342124,
                                    43841.176668801345
                                ],
                                [
                                    388069.2656683476,
                                    43841.3160913242
                                ],
                                [
                                    388077.27546733565,
                                    43852.289703526534
                                ],
                                [
                                    388077.27546733565,
                                    43852.289703526534
                                ],
                                [
                                    388077.27546733565,
                                    43852.289703526534
                                ],
                                [
                                    388077.27546733565,
                                    43852.289703526534
                                ],
                                [
                                    388085.0869085663,
                                    43852.15029074531
                                ],
                                [
                                    388085.0869085663,
                                    43852.15029074531
                                ],
                                [
                                    388085.0869085663,
                                    43852.15029074531
                                ],
                                [
                                    388085.2852389751,
                                    43863.26332566328
                                ],
                                [
                                    388054.6346889532,
                                    43897.160140909255
                                ],
                                [
                                    388047.2201055356,
                                    43919.525663995184
                                ],
                                [
                                    388015.77621637145,
                                    43908.97053225245
                                ],
                                [
                                    388008.16331505054,
                                    43920.22306835186
                                ],
                                [
                                    388024.3813620337,
                                    43953.283185805194
                                ],
                                [
                                    388056.8169667746,
                                    44019.403542771935
                                ],
                                [
                                    388064.8265773566,
                                    44030.37713855412
                                ],
                                [
                                    388065.0249548028,
                                    44041.490176375955
                                ],
                                [
                                    388065.0249548028,
                                    44041.490176375955
                                ],
                                [
                                    388065.22333259217,
                                    44052.603214383125
                                ],
                                [
                                    388065.22333259217,
                                    44052.603214383125
                                ],
                                [
                                    388065.42171072477,
                                    44063.71625257563
                                ],
                                [
                                    388057.6105326424,
                                    44063.85569440108
                                ],
                                [
                                    388057.80892496736,
                                    44074.968732764944
                                ],
                                [
                                    388049.9977607401,
                                    44075.10818431713
                                ],
                                [
                                    388049.9977607401,
                                    44075.10818431713
                                ],
                                [
                                    388042.18659651856,
                                    44075.247645604424
                                ],
                                [
                                    388042.18659651856,
                                    44075.247645604424
                                ],
                                [
                                    388049.9977607401,
                                    44075.10818431713
                                ],
                                [
                                    388027.1596133187,
                                    44108.8657134762
                                ],
                                [
                                    388019.1500280615,
                                    44097.89216506854
                                ],
                                [
                                    388019.3484906626,
                                    44109.005203940906
                                ],
                                [
                                    388027.1596133187,
                                    44108.8657134762
                                ],
                                [
                                    388011.93432194326,
                                    44131.37078242097
                                ],
                                [
                                    388004.12322699756,
                                    44131.510292337276
                                ],
                                [
                                    388004.12322699756,
                                    44131.510292337276
                                ],
                                [
                                    388011.93432194326,
                                    44131.37078242097
                                ],
                                [
                                    387996.90764862584,
                                    44164.988930733874
                                ],
                                [
                                    387988.8980755245,
                                    44154.01542033721
                                ],
                                [
                                    387989.09659524006,
                                    44165.12846009433
                                ],
                                [
                                    387996.90764862584,
                                    44164.988930733874
                                ],
                                [
                                    388004.71870201745,
                                    44164.84941110574
                                ],
                                [
                                    387989.4936357014,
                                    44187.35454015527
                                ],
                                [
                                    387981.8811446155,
                                    44198.6071195323
                                ],
                                [
                                    387981.8811446155,
                                    44198.6071195323
                                ],
                                [
                                    387974.0701327899,
                                    44198.74666833598
                                ],
                                [
                                    387974.0701327899,
                                    44198.74666833598
                                ],
                                [
                                    387974.0701327899,
                                    44198.74666833598
                                ],
                                [
                                    387966.2591209701,
                                    44198.88622687571
                                ],
                                [
                                    387966.2591209701,
                                    44198.88622687571
                                ],
                                [
                                    387974.2686815781,
                                    44209.859708809294
                                ],
                                [
                                    387966.45768360794,
                                    44209.999267338775
                                ],
                                [
                                    387943.22329426225,
                                    44221.53104196116
                                ],
                                [
                                    387935.412310165,
                                    44221.67063942179
                                ],
                                [
                                    387935.412310165,
                                    44221.67063942179
                                ],
                                [
                                    387943.4218991358,
                                    44232.64408276696
                                ],
                                [
                                    387912.37667879567,
                                    44244.31557193585
                                ],
                                [
                                    387912.37667879567,
                                    44244.31557193585
                                ],
                                [
                                    387912.37667879567,
                                    44244.31557193585
                                ],
                                [
                                    387904.56572242104,
                                    44244.455208315514
                                ],
                                [
                                    387912.37667879567,
                                    44244.31557193585
                                ],
                                [
                                    387897.152143713,
                                    44266.82093685772
                                ],
                                [
                                    387874.11681987357,
                                    44289.46601666976
                                ],
                                [
                                    387866.3059189269,
                                    44289.60570169054
                                ],
                                [
                                    387866.50466435915,
                                    44300.718743511476
                                ],
                                [
                                    387858.69377726817,
                                    44300.85843825713
                                ],
                                [
                                    387850.88289018313,
                                    44300.998142737895
                                ],
                                [
                                    387835.4599172056,
                                    44312.390622871
                                ],
                                [
                                    387835.4599172056,
                                    44312.390622871
                                ],
                                [
                                    387835.4599172056,
                                    44312.390622871
                                ],
                                [
                                    387827.6490439879,
                                    44312.53035654593
                                ],
                                [
                                    387835.4599172056,
                                    44312.390622871
                                ],
                                [
                                    387812.22614063846,
                                    44323.92289522942
                                ],
                                [
                                    387796.8032930557,
                                    44335.315472997725
                                ],
                                [
                                    387788.99244756694,
                                    44335.455255327746
                                ],
                                [
                                    387765.9577651911,
                                    44358.10074579995
                                ],
                                [
                                    387758.1469474256,
                                    44358.240567050874
                                ],
                                [
                                    387758.1469474256,
                                    44358.240567050874
                                ],
                                [
                                    387758.3458888192,
                                    44369.353609853424
                                ],
                                [
                                    387758.3458888192,
                                    44369.353609853424
                                ],
                                [
                                    387758.3458888192,
                                    44369.353609853424
                                ],
                                [
                                    387750.5350849095,
                                    44369.49344083108
                                ],
                                [
                                    387750.7340404971,
                                    44380.60648380965
                                ],
                                [
                                    387750.7340404971,
                                    44380.60648380965
                                ],
                                [
                                    387758.54483055684,
                                    44380.466652840376
                                ],
                                [
                                    387758.54483055684,
                                    44380.466652840376
                                ],
                                [
                                    387758.54483055684,
                                    44380.466652840376
                                ],
                                [
                                    387758.54483055684,
                                    44380.466652840376
                                ],
                                [
                                    387758.54483055684,
                                    44380.466652840376
                                ],
                                [
                                    387758.74377263867,
                                    44391.5796960108
                                ],
                                [
                                    387766.5545488544,
                                    44391.43987478409
                                ],
                                [
                                    387766.5545488544,
                                    44391.43987478409
                                ],
                                [
                                    387766.5545488544,
                                    44391.43987478409
                                ],
                                [
                                    387766.5545488544,
                                    44391.43987478409
                                ],
                                [
                                    387836.8515350606,
                                    44390.181921797805
                                ],
                                [
                                    387837.0503389869,
                                    44401.294965233654
                                ],
                                [
                                    387837.0503389869,
                                    44401.294965233654
                                ],
                                [
                                    387836.8515350606,
                                    44390.181921797805
                                ],
                                [
                                    387852.671863842,
                                    44401.01552722044
                                ],
                                [
                                    387860.4826262783,
                                    44400.875822816044
                                ],
                                [
                                    387883.9149136228,
                                    44400.45676800795
                                ],
                                [
                                    387883.9149136228,
                                    44400.45676800795
                                ],
                                [
                                    387883.9149136228,
                                    44400.45676800795
                                ],
                                [
                                    387883.9149136228,
                                    44400.45676800795
                                ],
                                [
                                    387922.9687259808,
                                    44399.75853801519
                                ],
                                [
                                    387922.9687259808,
                                    44399.75853801519
                                ],
                                [
                                    387922.9687259808,
                                    44399.75853801519
                                ],
                                [
                                    387922.9687259808,
                                    44399.75853801519
                                ],
                                [
                                    387922.9687259808,
                                    44399.75853801519
                                ],
                                [
                                    387930.7794884702,
                                    44399.61892121937
                                ],
                                [
                                    387961.82395615894,
                                    44387.94750781264
                                ],
                                [
                                    387977.44550890184,
                                    44387.66838128399
                                ],
                                [
                                    388016.4993908623,
                                    44386.97073531244
                                ],
                                [
                                    388016.30090582813,
                                    44375.857691866346
                                ],
                                [
                                    388016.30090582813,
                                    44375.857691866346
                                ],
                                [
                                    388039.5348334834,
                                    44364.32617778517
                                ],
                                [
                                    388070.57966262865,
                                    44352.65530983545
                                ],
                                [
                                    388078.39048062905,
                                    44352.51587796025
                                ],
                                [
                                    388117.44457071915,
                                    44351.8188645998
                                ],
                                [
                                    388117.44457071915,
                                    44351.8188645998
                                ],
                                [
                                    388117.44457071915,
                                    44351.8188645998
                                ],
                                [
                                    388117.44457071915,
                                    44351.8188645998
                                ],
                                [
                                    388133.06620679615,
                                    44351.54012739472
                                ],
                                [
                                    388156.3004262485,
                                    44340.00905155204
                                ],
                                [
                                    388171.9220900838,
                                    44339.73041167576
                                ],
                                [
                                    388187.34557497746,
                                    44328.338767838664
                                ],
                                [
                                    388195.1564207653,
                                    44328.19948196318
                                ],
                                [
                                    388210.77811235865,
                                    44327.92093941383
                                ],
                                [
                                    388218.3908349409,
                                    44316.66863999516
                                ],
                                [
                                    388234.01255426917,
                                    44316.39015583508
                                ],
                                [
                                    388226.0035855714,
                                    44305.41635047551
                                ],
                                [
                                    388264.85991377383,
                                    44293.60721928533
                                ],
                                [
                                    388288.09457843046,
                                    44282.0766405426
                                ],
                                [
                                    388311.32932658005,
                                    44270.54614954535
                                ],
                                [
                                    388334.7620719878,
                                    44270.12878824398
                                ],
                                [
                                    388342.37508721976,
                                    44258.87664531451
                                ],
                                [
                                    388357.9969452318,
                                    44258.598472571
                                ],
                                [
                                    388404.66473063134,
                                    44246.65114611946
                                ],
                                [
                                    388482.3788603517,
                                    44223.035367133096
                                ],
                                [
                                    388505.6141646331,
                                    44211.5056067938
                                ],
                                [
                                    388536.8581027631,
                                    44210.95011779666
                                ],
                                [
                                    388560.0935460035,
                                    44199.420561979525
                                ],
                                [
                                    388575.5180604595,
                                    44188.029893165454
                                ],
                                [
                                    388614.3757091042,
                                    44176.22295324691
                                ],
                                [
                                    388629.8003766686,
                                    44164.83242098801
                                ],
                                [
                                    388645.2250999951,
                                    44153.44192781672
                                ],
                                [
                                    388645.2250999951,
                                    44153.44192781672
                                ],
                                [
                                    388676.07471393415,
                                    44130.661058736965
                                ],
                                [
                                    388706.9245509202,
                                    44107.880346007645
                                ],
                                [
                                    388714.7356602395,
                                    44107.74171217438
                                ],
                                [
                                    388745.58574799274,
                                    44084.96119471826
                                ],
                                [
                                    388776.23894059006,
                                    44051.067794484086
                                ],
                                [
                                    388776.23894059006,
                                    44051.067794484086
                                ],
                                [
                                    388807.08953050885,
                                    44028.28759005945
                                ],
                                [
                                    388837.7433377658,
                                    43994.394503712654
                                ],
                                [
                                    388853.1688559248,
                                    43983.004538475536
                                ],
                                [
                                    388868.5944298434,
                                    43971.614612326026
                                ],
                                [
                                    388884.0200595219,
                                    43960.224725264125
                                ],
                                [
                                    388914.87148615636,
                                    43937.44506840501
                                ],
                                [
                                    388930.2972831125,
                                    43926.055298605
                                ],
                                [
                                    388961.14904430136,
                                    43903.27587627247
                                ],
                                [
                                    388976.5750085337,
                                    43891.88622373715
                                ],
                                [
                                    388976.5750085337,
                                    43891.88622373715
                                ],
                                [
                                    388992.0010285247,
                                    43880.49661028944
                                ],
                                [
                                    389007.4271042738,
                                    43869.10703593027
                                ],
                                [
                                    389030.66465001454,
                                    43857.579265750945
                                ],
                                [
                                    389030.66465001454,
                                    43857.579265750945
                                ],
                                [
                                    389038.2794230464,
                                    43846.32800447475
                                ],
                                [
                                    389069.13196485036,
                                    43823.54912937153
                                ],
                                [
                                    389069.13196485036,
                                    43823.54912937153
                                ],
                                [
                                    389084.55831938866,
                                    43812.15975044947
                                ],
                                [
                                    389084.55831938866,
                                    43812.15975044947
                                ],
                                [
                                    389084.55831938866,
                                    43812.15975044947
                                ],
                                [
                                    389084.55831938866,
                                    43812.15975044947
                                ],
                                [
                                    389099.98472968413,
                                    43800.770410619676
                                ],
                                [
                                    389099.98472968413,
                                    43800.770410619676
                                ],
                                [
                                    389116.00069981976,
                                    43822.72021623328
                                ],
                                [
                                    389116.00069981976,
                                    43822.72021623328
                                ],
                                [
                                    389107.7962132181,
                                    43800.6322730137
                                ],
                                [
                                    389107.7962132181,
                                    43800.6322730137
                                ],
                                [
                                    389107.7962132181,
                                    43800.6322730137
                                ],
                                [
                                    389115.607696758,
                                    43800.49414514378
                                ],
                                [
                                    389131.0341905308,
                                    43789.10488332063
                                ],
                                [
                                    389131.0341905308,
                                    43789.10488332063
                                ],
                                [
                                    389131.0341905308,
                                    43789.10488332063
                                ],
                                [
                                    389131.0341905308,
                                    43789.10488332063
                                ],
                                [
                                    389154.46868276445,
                                    43788.69061649684
                                ],
                                [
                                    389154.46868276445,
                                    43788.69061649684
                                ],
                                [
                                    389154.46868276445,
                                    43788.69061649684
                                ],
                                [
                                    389154.46868276445,
                                    43788.69061649684
                                ],
                                [
                                    389177.9031750499,
                                    43788.2764372807
                                ],
                                [
                                    389193.52616993565,
                                    43788.00036647543
                                ],
                                [
                                    389193.52616993565,
                                    43788.00036647543
                                ],
                                [
                                    389193.52616993565,
                                    43788.00036647543
                                ],
                                [
                                    389193.52616993565,
                                    43788.00036647543
                                ],
                                [
                                    389193.52616993565,
                                    43788.00036647543
                                ],
                                [
                                    389224.77215977595,
                                    43787.448341676034
                                ],
                                [
                                    389224.77215977595,
                                    43787.448341676034
                                ],
                                [
                                    389224.77215977595,
                                    43787.448341676034
                                ],
                                [
                                    389224.77215977595,
                                    43787.448341676034
                                ],
                                [
                                    389232.7799505436,
                                    43798.42339520436
                                ],
                                [
                                    389272.0335931495,
                                    43808.8466675533
                                ],
                                [
                                    389279.84506296134,
                                    43808.7087441124
                                ],
                                [
                                    389272.0335931495,
                                    43808.8466675533
                                ],
                                [
                                    389279.84506296134,
                                    43808.7087441124
                                ],
                                [
                                    389279.84506296134,
                                    43808.7087441124
                                ],
                                [
                                    389295.6641857865,
                                    43819.54596225545
                                ],
                                [
                                    389280.23748506303,
                                    43830.934815910645
                                ],
                                [
                                    389272.4260429483,
                                    43831.07273933757
                                ],
                                [
                                    389272.6222683569,
                                    43842.18577550445
                                ],
                                [
                                    389288.44132294605,
                                    43853.022974769585
                                ],
                                [
                                    389288.63752133644,
                                    43864.136011320166
                                ],
                                [
                                    389312.0717230947,
                                    43863.72232872434
                                ],
                                [
                                    389319.8831236924,
                                    43863.58445399441
                                ],
                                [
                                    389327.8906537822,
                                    43874.55962577369
                                ],
                                [
                                    389335.7020405427,
                                    43874.42177051958
                                ],
                                [
                                    389350.93263853935,
                                    43851.920015801676
                                ],
                                [
                                    389358.94012676686,
                                    43862.8952263603
                                ],
                                [
                                    389366.9475876421,
                                    43873.870446850546
                                ],
                                [
                                    389374.7589744313,
                                    43873.73264026921
                                ],
                                [
                                    389390.5777670633,
                                    43884.57009333186
                                ],
                                [
                                    389414.20786378323,
                                    43895.269827653654
                                ],
                                [
                                    389453.26465947216,
                                    43894.58118419815
                                ],
                                [
                                    389484.5100961268,
                                    43894.03044464905
                                ],
                                [
                                    389507.944173678,
                                    43893.61749219708
                                ],
                                [
                                    389539.1896104934,
                                    43893.067025208846
                                ],
                                [
                                    389586.05776588846,
                                    43892.241616752
                                ],
                                [
                                    389632.92592149024,
                                    43891.41655872855
                                ],
                                [
                                    389664.1713586727,
                                    43890.86671472993
                                ],
                                [
                                    389711.0395146184,
                                    43890.04224076029
                                ],
                                [
                                    389757.7123022823,
                                    43878.10507963225
                                ],
                                [
                                    389780.9510953774,
                                    43866.58011181932
                                ],
                                [
                                    389819.81277387694,
                                    43854.78071854077
                                ],
                                [
                                    389842.85654686345,
                                    43832.142947657034
                                ],
                                [
                                    389873.9071025658,
                                    43820.48111799732
                                ],
                                [
                                    389873.9071025658,
                                    43820.48111799732
                                ],
                                [
                                    389897.34143025085,
                                    43820.06962553505
                                ],
                                [
                                    389897.34143025085,
                                    43820.06962553505
                                ],
                                [
                                    389912.96431540267,
                                    43819.795345896855
                                ],
                                [
                                    389928.7822627081,
                                    43830.634142047726
                                ],
                                [
                                    389936.59369145555,
                                    43830.49703630712
                                ],
                                [
                                    389936.59369145555,
                                    43830.49703630712
                                ],
                                [
                                    389944.60015497985,
                                    43841.4729773514
                                ],
                                [
                                    389976.2357744216,
                                    43863.150765417144
                                ],
                                [
                                    390007.87117372704,
                                    43884.82871009596
                                ],
                                [
                                    390023.6887908282,
                                    43895.6677411627
                                ],
                                [
                                    390062.94034857384,
                                    43906.095932371914
                                ],
                                [
                                    390086.3743443043,
                                    43905.68514096644
                                ],
                                [
                                    390101.99700815324,
                                    43905.41132870037
                                ],
                                [
                                    390141.0536678754,
                                    43904.72696838342
                                ],
                                [
                                    390180.1103277402,
                                    43904.04285142105
                                ],
                                [
                                    390226.7837815219,
                                    43892.109193848446
                                ],
                                [
                                    390281.4632027523,
                                    43891.15224771667
                                ],
                                [
                                    390320.5199323736,
                                    43890.46900678892
                                ],
                                [
                                    390367.3880081073,
                                    43889.6494389046
                                ],
                                [
                                    390398.43915880437,
                                    43877.9902165588
                                ],
                                [
                                    390429.49042071716,
                                    43866.33115007728
                                ],
                                [
                                    390452.92454188864,
                                    43865.92173111718
                                ],
                                [
                                    390460.735915624,
                                    43865.78527759854
                                ],
                                [
                                    390468.35318143445,
                                    43854.53579566814
                                ],
                                [
                                    390483.9759566305,
                                    43854.26293728687
                                ],
                                [
                                    390483.9759566305,
                                    43854.26293728687
                                ],
                                [
                                    390491.78734423703,
                                    43854.12652269751
                                ],
                                [
                                    390491.78734423703,
                                    43854.12652269751
                                ],
                                [
                                    390491.78734423703,
                                    43854.12652269751
                                ],
                                [
                                    390499.5987318492,
                                    43853.9901178414
                                ],
                                [
                                    390530.456289077,
                                    43831.21851989068
                                ],
                                [
                                    390530.456289077,
                                    43831.21851989068
                                ],
                                [
                                    390545.8851513192,
                                    43819.83277954813
                                ],
                                [
                                    390545.8851513192,
                                    43819.83277954813
                                ],
                                [
                                    390545.8851513192,
                                    43819.83277954813
                                ],
                                [
                                    390545.6911832161,
                                    43808.71974205598
                                ],
                                [
                                    390545.6911832161,
                                    43808.71974205598
                                ],
                                [
                                    390561.31406931346,
                                    43808.44707829319
                                ],
                                [
                                    390561.31406931346,
                                    43808.44707829319
                                ],
                                [
                                    390561.31406931346,
                                    43808.44707829319
                                ],
                                [
                                    390561.31406931346,
                                    43808.44707829319
                                ],
                                [
                                    390569.1255123705,
                                    43808.31076101214
                                ],
                                [
                                    390568.9315861482,
                                    43797.197723680176
                                ],
                                [
                                    390576.74304305925,
                                    43797.061416125856
                                ],
                                [
                                    390592.1720725568,
                                    43785.6757930452
                                ],
                                [
                                    390599.9835433336,
                                    43785.53951468598
                                ],
                                [
                                    390615.6064849036,
                                    43785.2669871673
                                ],
                                [
                                    390623.22412708413,
                                    43774.0177009888
                                ],
                                [
                                    390631.03561173176,
                                    43773.88146155793
                                ],
                                [
                                    390631.03561173176,
                                    43773.88146155793
                                ],
                                [
                                    390631.2294264964,
                                    43784.99449858628
                                ],
                                [
                                    390638.8470963849,
                                    43773.74523186125
                                ],
                                [
                                    390639.0408973012,
                                    43784.85826889705
                                ],
                                [
                                    390646.8523681118,
                                    43784.72204894107
                                ],
                                [
                                    390654.6638389279,
                                    43784.585838721134
                                ],
                                [
                                    390662.66906945664,
                                    43795.56267547887
                                ],
                                [
                                    390670.6742726293,
                                    43806.53952217009
                                ],
                                [
                                    390678.679448446,
                                    43817.51637879666
                                ],
                                [
                                    390678.679448446,
                                    43817.51637879666
                                ],
                                [
                                    390686.49087773985,
                                    43817.38020753488
                                ],
                                [
                                    390694.49601235805,
                                    43828.3570838375
                                ],
                                [
                                    390702.3074278148,
                                    43828.22093205433
                                ],
                                [
                                    390702.3074278148,
                                    43828.22093205433
                                ],
                                [
                                    390710.3125212341,
                                    43839.197828032076
                                ],
                                [
                                    390718.1239228538,
                                    43839.061695724726
                                ],
                                [
                                    390725.93532447924,
                                    43838.92557315063
                                ],
                                [
                                    390733.7467261102,
                                    43838.789460311644
                                ],
                                [
                                    390741.55812774686,
                                    43838.65335720591
                                ],
                                [
                                    390749.3695293892,
                                    43838.517263834365
                                ],
                                [
                                    390756.98733617074,
                                    43827.26814211905
                                ],
                                [
                                    390764.79875167296,
                                    43827.13206820842
                                ],
                                [
                                    390772.99730185466,
                                    43849.222080401145
                                ],
                                [
                                    390781.3893526484,
                                    43882.42514193151
                                ],
                                [
                                    390789.58778155374,
                                    43904.51517550368
                                ],
                                [
                                    390805.0169049456,
                                    43893.13007617276
                                ],
                                [
                                    390805.0169049456,
                                    43893.13007617276
                                ],
                                [
                                    390805.0169049456,
                                    43893.13007617276
                                ],
                                [
                                    390805.2104187302,
                                    43904.24311540183
                                ],
                                [
                                    390805.0169049456,
                                    43893.13007617276
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390805.2104187302,
                                    43904.24311540183
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390813.02173732687,
                                    43904.107099951245
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390813.2152375977,
                                    43915.22013937123
                                ],
                                [
                                    390829.4182668403,
                                    43948.28725710139
                                ],
                                [
                                    390845.6211329343,
                                    43981.35441551916
                                ],
                                [
                                    390869.8284227045,
                                    44025.39870870765
                                ],
                                [
                                    390877.8329821734,
                                    44036.375812726095
                                ],
                                [
                                    390885.83751428494,
                                    44047.35292668082
                                ],
                                [
                                    390885.83751428494,
                                    44047.35292668082
                                ],
                                [
                                    390886.0308942677,
                                    44058.46596856136
                                ],
                                [
                                    390893.842019039,
                                    44058.330050566234
                                ],
                                [
                                    390932.8976429807,
                                    44057.650606598705
                                ],
                                [
                                    390933.0909402046,
                                    44068.76364871394
                                ],
                                [
                                    390909.8509464744,
                                    44080.28432814218
                                ],
                                [
                                    390918.04869508056,
                                    44102.37452448066
                                ],
                                [
                                    390910.6243062396,
                                    44124.73649907857
                                ],
                                [
                                    390903.1999741383,
                                    44147.09848411195
                                ],
                                [
                                    390887.77132916753,
                                    44158.483353775926
                                ],
                                [
                                    390872.7295630075,
                                    44192.09435048979
                                ],
                                [
                                    390857.3010856103,
                                    44203.47929866612
                                ],
                                [
                                    390849.68359481776,
                                    44214.72830964066
                                ],
                                [
                                    390849.4901409053,
                                    44203.61526522599
                                ],
                                [
                                    390849.68359481776,
                                    44214.72830964066
                                ],
                                [
                                    390841.6791962058,
                                    44203.75124152098
                                ],
                                [
                                    390841.6791962058,
                                    44203.75124152098
                                ],
                                [
                                    390849.68359481776,
                                    44214.72830964066
                                ],
                                [
                                    390842.066132064,
                                    44225.97733052075
                                ],
                                [
                                    390834.2552150687,
                                    44226.113316533156
                                ],
                                [
                                    390834.448697349,
                                    44237.226361299865
                                ],
                                [
                                    390802.8180098023,
                                    44215.544313373975
                                ],
                                [
                                    390802.8180098023,
                                    44215.544313373975
                                ],
                                [
                                    390826.63779420883,
                                    44237.36235703807
                                ],
                                [
                                    390819.02040138806,
                                    44248.611407447606
                                ],
                                [
                                    390819.02040138806,
                                    44248.611407447606
                                ],
                                [
                                    390819.02040138806,
                                    44248.611407447606
                                ],
                                [
                                    390819.02040138806,
                                    44248.611407447606
                                ],
                                [
                                    390781.12743944087,
                                    44315.96985400468
                                ],
                                [
                                    390781.12743944087,
                                    44315.96985400468
                                ],
                                [
                                    390773.3166332863,
                                    44316.10591782536
                                ],
                                [
                                    390781.12743944087,
                                    44315.96985400468
                                ],
                                [
                                    390765.69943674054,
                                    44327.35503754392
                                ],
                                [
                                    390742.07340872503,
                                    44316.650270449
                                ],
                                [
                                    390742.2670598767,
                                    44327.763316588476
                                ],
                                [
                                    390765.8930466787,
                                    44338.46808389295
                                ],
                                [
                                    390773.7038251287,
                                    44338.33201035485
                                ],
                                [
                                    390773.7038251287,
                                    44338.33201035485
                                ],
                                [
                                    390766.2802675597,
                                    44360.69417713955
                                ],
                                [
                                    390758.8567667345,
                                    44383.05635436252
                                ],
                                [
                                    390758.8567667345,
                                    44383.05635436252
                                ],
                                [
                                    390751.04604369425,
                                    44383.19244733639
                                ],
                                [
                                    390743.2353206598,
                                    44383.32855004538
                                ],
                                [
                                    390743.42897382134,
                                    44394.44159728754
                                ],
                                [
                                    390735.61826464225,
                                    44394.5777097214
                                ],
                                [
                                    390728.0012366646,
                                    44405.82687930018
                                ],
                                [
                                    390728.0012366646,
                                    44405.82687930018
                                ],
                                [
                                    390728.1949181955,
                                    44416.93992689438
                                ],
                                [
                                    390681.1370648422,
                                    44406.64381667785
                                ],
                                [
                                    390681.3308294711,
                                    44417.7568642227
                                ],
                                [
                                    390704.95659722254,
                                    44428.46139950771
                                ],
                                [
                                    390712.7672648297,
                                    44428.32524816133
                                ],
                                [
                                    390712.7672648297,
                                    44428.32524816133
                                ],
                                [
                                    390705.92521932407,
                                    44484.02664103173
                                ],
                                [
                                    390713.7358176824,
                                    44483.89048972633
                                ],
                                [
                                    390713.7358176824,
                                    44483.89048972633
                                ],
                                [
                                    390713.7358176824,
                                    44483.89048972633
                                ],
                                [
                                    390714.123241169,
                                    44506.116587638855
                                ],
                                [
                                    390714.123241169,
                                    44506.116587638855
                                ],
                                [
                                    390714.123241169,
                                    44506.116587638855
                                ],
                                [
                                    390706.7001230371,
                                    44528.47883755807
                                ],
                                [
                                    390706.89384980313,
                                    44539.59188714903
                                ],
                                [
                                    390706.89384980313,
                                    44539.59188714903
                                ],
                                [
                                    390707.0875769042,
                                    44550.70493692439
                                ],
                                [
                                    390707.0875769042,
                                    44550.70493692439
                                ],
                                [
                                    390707.28130434046,
                                    44561.817986884154
                                ],
                                [
                                    390699.47080293717,
                                    44561.954147865064
                                ],
                                [
                                    390699.47080293717,
                                    44561.954147865064
                                ],
                                [
                                    390699.47080293717,
                                    44561.954147865064
                                ],
                                [
                                    390715.0918057494,
                                    44561.681835635565
                                ],
                                [
                                    390715.47923392704,
                                    44583.90793612134
                                ],
                                [
                                    390715.6729485184,
                                    44595.02098663896
                                ],
                                [
                                    390715.6729485184,
                                    44595.02098663896
                                ],
                                [
                                    390716.0603787065,
                                    44617.24708822649
                                ],
                                [
                                    390724.2582146989,
                                    44639.3370490931
                                ],
                                [
                                    390724.2582146989,
                                    44639.3370490931
                                ],
                                [
                                    390724.4519171155,
                                    44650.45010053925
                                ],
                                [
                                    390740.4600487983,
                                    44672.403950319625
                                ],
                                [
                                    390748.65773580596,
                                    44694.49394231662
                                ],
                                [
                                    390765.0529476546,
                                    44738.67395781726
                                ],
                                [
                                    390765.2465838346,
                                    44749.78701095749
                                ],
                                [
                                    390773.05684983043,
                                    44749.65092798695
                                ],
                                [
                                    390789.0645721018,
                                    44771.60489813145
                                ],
                                [
                                    390796.8748104142,
                                    44771.4688443793
                                ],
                                [
                                    390805.07218493207,
                                    44793.55890801083
                                ],
                                [
                                    390813.07595030667,
                                    44804.53592785355
                                ],
                                [
                                    390821.27322989126,
                                    44826.62601211388
                                ],
                                [
                                    390821.8538566114,
                                    44859.965176672675
                                ],
                                [
                                    390830.05104259506,
                                    44882.05527256336
                                ],
                                [
                                    390838.0546583083,
                                    44893.03232316766
                                ],
                                [
                                    390838.4416910677,
                                    44915.25843492616
                                ],
                                [
                                    390846.4452523879,
                                    44926.235495850444
                                ],
                                [
                                    390846.83225945395,
                                    44948.46160873026
                                ],
                                [
                                    390847.0257634889,
                                    44959.57466544397
                                ],
                                [
                                    390839.40927882335,
                                    44970.823717542924
                                ],
                                [
                                    390832.17988801637,
                                    45004.298894228414
                                ],
                                [
                                    390816.94711563934,
                                    45026.79704863392
                                ],
                                [
                                    390817.140677421,
                                    45037.910106602125
                                ],
                                [
                                    390817.3342395374,
                                    45049.02316475473
                                ],
                                [
                                    390809.7179237841,
                                    45060.27225716226
                                ],
                                [
                                    390817.7213647745,
                                    45071.24928161129
                                ],
                                [
                                    390896.5937090723,
                                    45114.34171262104
                                ],
                                [
                                    390928.0263157004,
                                    45124.91112276632
                                ],
                                [
                                    390983.0814302864,
                                    45146.18623089045
                                ],
                                [
                                    391014.3205004119,
                                    45145.6430098759
                                ],
                                [
                                    391100.61407770746,
                                    45166.376075902954
                                ],
                                [
                                    391116.2335575274,
                                    45166.10473798122
                                ],
                                [
                                    391139.66277730075,
                                    45165.697804103605
                                ],
                                [
                                    391225.56991691573,
                                    45164.206462738104
                                ],
                                [
                                    391233.1868252332,
                                    45152.95788404159
                                ],
                                [
                                    391248.80633295234,
                                    45152.68687705975
                                ],
                                [
                                    391264.4258406947,
                                    45152.41590901371
                                ],
                                [
                                    391279.8526002187,
                                    45141.031919427216
                                ],
                                [
                                    391303.2819034638,
                                    45140.62559874356
                                ],
                                [
                                    391318.7087603372,
                                    45129.241706622764
                                ],
                                [
                                    391334.3283235883,
                                    45128.97091375571
                                ],
                                [
                                    391373.18465045595,
                                    45117.18104172591
                                ],
                                [
                                    391404.2313069239,
                                    45105.52670739032
                                ],
                                [
                                    391435.4705445119,
                                    45104.985588822514
                                ],
                                [
                                    391498.1413793752,
                                    45115.01687907521
                                ],
                                [
                                    391505.9511749816,
                                    45114.881701647304
                                ],
                                [
                                    391537.57493877254,
                                    45136.567210223526
                                ],
                                [
                                    391561.19649218797,
                                    45147.2749139769
                                ],
                                [
                                    391584.8179628808,
                                    45157.982705568895
                                ],
                                [
                                    391584.8179628808,
                                    45157.982705568895
                                ],
                                [
                                    391592.81989800534,
                                    45168.960696422495
                                ],
                                [
                                    391592.81989800534,
                                    45168.960696422495
                                ],
                                [
                                    391609.20802280144,
                                    45213.14283160027
                                ],
                                [
                                    391625.01950597565,
                                    45223.985821305774
                                ],
                                [
                                    391648.8326776733,
                                    45245.80691055767
                                ],
                                [
                                    391664.83608272526,
                                    45267.763061148115
                                ],
                                [
                                    391665.2202300977,
                                    45289.98918750603
                                ],
                                [
                                    391673.6059862001,
                                    45323.19340556674
                                ],
                                [
                                    391673.7980475295,
                                    45334.30646958295
                                ],
                                [
                                    391673.7980475295,
                                    45334.30646958295
                                ],
                                [
                                    391681.79961404623,
                                    45345.28457067441
                                ],
                                [
                                    391689.9931878202,
                                    45367.37574628461
                                ],
                                [
                                    391721.6150559375,
                                    45389.06215998251
                                ],
                                [
                                    391745.0434044051,
                                    45388.65747517254
                                ],
                                [
                                    391768.47175292484,
                                    45388.25287796836
                                ],
                                [
                                    391799.7095510318,
                                    45387.71355130337
                                ],
                                [
                                    391830.75556327443,
                                    45376.06131528225
                                ],
                                [
                                    391846.37449011195,
                                    45375.7917882083
                                ],
                                [
                                    391869.80288041173,
                                    45375.38757060282
                                ],
                                [
                                    391893.2312707635,
                                    45374.9834406022
                                ],
                                [
                                    391921.8338843861,
                                    45674.63222294301
                                ],
                                [
                                    391585.6585669924,
                                    45658.20571983233
                                ],
                                [
                                    388885.73032189667,
                                    44938.44959934149
                                ],
                                [
                                    387535.6201611266,
                                    44584.56050380599
                                ],
                                [
                                    384326.01249244413,
                                    42552.99795718398
                                ],
                                [
                                    384658.50435364293,
                                    42357.89116502367
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(384326.01249244413 38581.468937805854,391921.8338843861 45674.63222294301)",
                    "plotSize": 19641270,
                    "plotNumber": "1/26",
                    "cadastralMunicipality": 2716,
                    "archived": false
                }
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0655,
                                46.402
                            ],
                            [
                                16.0655,
                                46.402
                            ],
                            [
                                16.0655,
                                46.4022
                            ],
                            [
                                16.0655,
                                46.4023
                            ],
                            [
                                16.0653,
                                46.4022
                            ],
                            [
                                16.064,
                                46.4022
                            ],
                            [
                                16.064,
                                46.402
                            ],
                            [
                                16.0655,
                                46.402
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 3,
                    "title": "",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ],
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ],
                                [
                                    581928.6559942313,
                                    140830.20728512574
                                ],
                                [
                                    581928.506288881,
                                    140841.32199976686
                                ],
                                [
                                    581913.2776352615,
                                    140830.00017188396
                                ],
                                [
                                    581813.3183008013,
                                    140828.65488370974
                                ],
                                [
                                    581813.6172891515,
                                    140806.42545447405
                                ],
                                [
                                    581928.9554041782,
                                    140807.97785640415
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581813.3183008013 140806.42545447405,581928.9554041782 140841.32199976686)",
                    "plotSize": 2650,
                    "plotNumber": "1550",
                    "cadastralMunicipality": 329,
                    "archived": false
                }
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0657,
                                46.402
                            ],
                            [
                                16.0658,
                                46.402
                            ],
                            [
                                16.0659,
                                46.402
                            ],
                            [
                                16.0657,
                                46.4025
                            ],
                            [
                                16.0657,
                                46.4024
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0657,
                                46.402
                            ]
                        ]
                    ]
                },
                "properties": {
                    "id": 4,
                    "title": "test",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ],
                                [
                                    581952.0230268631,
                                    140808.28859928716
                                ],
                                [
                                    581959.7122344008,
                                    140808.39219969139
                                ],
                                [
                                    581943.5851520284,
                                    140863.75858164858
                                ],
                                [
                                    581943.7348859881,
                                    140852.64386666194
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581936.4948928506 140808.18500860408,581959.7122344008 140863.75858164858)",
                    "plotSize": 598,
                    "plotNumber": "1581",
                    "cadastralMunicipality": 329,
                    "archived": false
                }
            }
        ]
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get plot by id
### Method: GET
>```
>{{SERVER_URL}}/plots/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "plots": [
        {
            "id": 2,
            "title": "Test polje",
            "note": "Lorem ipsum",
            "plotSize": 768,
            "plotNumber": "1581",
            "cadastralMunicipality": 329,
            "archived": false
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update plot
### Method: PUT
>```
>{{SERVER_URL}}/plots/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "Test polje CHANGED",
    "note": "Lorem ipsum CHANGED"
    //"plotNumber": "1581",
    //"cadastralMunicipality": 329
}
```

### Response: 200
```json
{
    "plot": {
        "id": 2,
        "title": "Test polje CHANGED",
        "note": "Lorem ipsum CHANGED",
        "boundary": "0103000020D20E000001000000080000005C8FC2F569C2214185EB51B8383001410AD7A3F078C221419A9999991F3001418FC2F5288FC22141C3F5285C21300141713D0AD776C2214166666666DA31014152B81E856CC2214114AE47E182310141666666E65DC221417B14AE47BD300141A4703D0A60C22141CDCCCCCC6E3001415C8FC2F569C2214185EB51B838300141",
        "bbox": "BOX(581934.95 140803.95,581959.58 140859.3)",
        "plotSize": 768,
        "plotNumber": "1581",
        "cadastralMunicipality": 329,
        "archived": false
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete plot
### Method: DELETE
>```
>{{SERVER_URL}}/plots/4
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "message": "Plot deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: service 


## End-point: add service all
### Method: POST
>```
>{{SERVER_URL}}/services
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "working it out",
    "note": "yes",
    "hours": 55,
    "cost": 420.69,
    "equipment_id": 4
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: add service minimal
### Method: POST
>```
>{{SERVER_URL}}/services
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "working minimally",
    "equipment_id": 4
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: list service
### Method: GET
>```
>{{SERVER_URL}}/services
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get service by equipment id
### Method: GET
>```
>{{SERVER_URL}}/services?equipment_id=1
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Query Params

|Param|value|
|---|---|
|equipment_id|1|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get by id
### Method: GET
>```
>{{SERVER_URL}}/services/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update service by id
### Method: PUT
>```
>{{SERVER_URL}}/services/3
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "updated title",
    "note": "blorgh"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete service
### Method: DELETE
>```
>{{SERVER_URL}}/services/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: job types 


## End-point: get all quantity types
### Method: GET
>```
>{{SERVER_URL}}/jobTypes/quantityTypes
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "quantityTypes": [
        "price_per_hour",
        "price_per_piece",
        "price_per_area"
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all job types by quantity type
### Method: GET
>```
>{{SERVER_URL}}/jobTypes?quantityType=price_per_hour
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Query Params

|Param|value|
|---|---|
|quantityType|price_per_hour|


### Response: 200
```json
{
    "jobTypes": [
        {
            "id": 1,
            "name": "Trganje koruze",
            "quantitytype": "price_per_hour",
            "price": "$45.00"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all job types
### Method: GET
>```
>{{SERVER_URL}}/jobTypes
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobTypes": [
        {
            "id": 1,
            "name": "Baliranje",
            "quantityType": "price_per_piece",
            "price": "$20.29"
        },
        {
            "id": 4,
            "name": "Trganje koruze",
            "quantityType": "price_per_hour",
            "price": "$45.00"
        }
    ]
}
```

### Response: 200
```json
{
    "jobTypes": [
        {
            "id": 1,
            "name": "Trganje koruze",
            "quantitytype": "price_per_hour",
            "price": "$45.00"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get job type by id
### Method: GET
>```
>{{SERVER_URL}}/jobTypes/4
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobType": {
        "id": 4,
        "name": "Trganje koruze",
        "quantityType": "price_per_hour",
        "price": "$45.00"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update job type
### Method: PUT
>```
>{{SERVER_URL}}/jobTypes/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "price": 40
}
```

### Response: 200
```json
{
    "jobType": {
        "id": 2,
        "name": "Trganje koruze",
        "quantityType": "price_per_hour",
        "price": "$40.00"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: add job type
### Method: POST
>```
>{{SERVER_URL}}/jobTypes
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "name": "Trganje koruze",
    "quantityType": "price_per_hour",
    "price": 45
}
```

### Response: 200
```json
{
    "jobType": {
        "id": 1,
        "name": "Baliranje",
        "quantityType": "price_per_piece",
        "price": "$20.29"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete job type
### Method: DELETE
>```
>{{SERVER_URL}}/jobTypes/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "message": "Job type deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: statistics 


## End-point: get all general statistics
### Method: GET
>```
>{{SERVER_URL}}/statistics
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "invoices": [
        {
            "id": 4,
            "title": "INVOICE2",
            "note": "NOTE1",
            "started": "2024-05-13T00:00:00.000Z",
            "ended": "2024-05-15T00:00:00.000Z",
            "isPaid": false,
            "dueDate": "2024-05-15T00:00:00.000Z",
            "customer_id": 1,
            "issuer_id": 8,
            "issuer": {
                "id": 8,
                "name": "test90",
                "address": "test2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
                "isTaxpayer": true,
                "phone": "090909090",
                "taxNumber": "123456789",
                "iban": "123456789123",
                "email": "testtest",
                "defaultIssuer": true
            },
            "customer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "totalPrice": "267"
        },
        {
            "id": 3,
            "title": "TEST123",
            "note": "TEST2",
            "started": "2024-05-16T00:00:00.000Z",
            "ended": null,
            "isPaid": false,
            "dueDate": null,
            "customer_id": 1,
            "issuer_id": 1,
            "issuer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "customer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "totalPrice": "0"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: invoice 

## 📁 Collection: job cost 


## End-point: get all jobCosts
### Method: GET
>```
>{{SERVER_URL}}/jobs/1/jobCosts
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobCosts": [
        {
            "id": 1,
            "title": "Prevozni stroški",
            "amount": "40.12",
            "job_id": 1
        },
        {
            "id": 2,
            "title": "Remen",
            "amount": "21.42",
            "job_id": 1
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get job cost by id
### Method: GET
>```
>{{SERVER_URL}}/jobCosts/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobCost": {
        "id": 2,
        "title": "Remen",
        "amount": "21.42",
        "job_id": 1
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: insert job cost
### Method: POST
>```
>{{SERVER_URL}}/jobs/1/jobCosts
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "Remen",
    "amount": 21.42,
    "job_id": 1
}
```

### Response: 200
```json
{
    "jobCost": {
        "id": 1,
        "title": "Prevozni stroški",
        "amount": "40.12",
        "job_id": 1
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update jobCost
### Method: PUT
>```
>{{SERVER_URL}}/jobCosts/1
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "amount": 40.0
}
```

### Response: 200
```json
{
    "jobCost": {
        "id": 1,
        "title": "Prevozni stroški",
        "amount": "40",
        "job_id": 1
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete job cost
### Method: DELETE
>```
>{{SERVER_URL}}/jobCosts/3
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
## 📁 Collection: plots 


## End-point: get all plots for job
### Method: GET
>```
>{{SERVER_URL}}/jobs/1/plots
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "plots": [
        {
            "id": 10,
            "title": "plot3",
            "note": "",
            "boundary": "0103000020D20E000001000000100000001CEE358179BF2141201C39977A5A0141AEE6C4CA86BF2141404454D7E95C0141BB1CEFAC94BF2141003E7F41A75E0141EE13068FA2BF214180B2B1AB64600141EE13068FA2BF214180B2B1AB6460014133CC0971B0BF214120A1EB1522620141E4A8C7B2CDBF2141E0F77C53E06301413FD4C640EBBF2141C03626A6456501413C1C9F8A41BF214180725D68EE650141D8DBF1D641BF2141207A5E7D956501411093442342BF2141E09A5F923C650141C817638D34BF21416061463D26630141D08AA42828BF2141E0E03F3CAC5F01414CDD8F0D29BF2141808C487BA15E0141B2E63BE10DBF2141400449D1745A01411CEE358179BF2141201C39977A5A0141",
            "bbox": "BOX(581510.9399101345 142158.60219004937,581621.6265169455 142525.8009594865)",
            "plotSize": 22048,
            "plotNumber": "453",
            "cadastralMunicipality": 329,
            "archived": false,
            "dateDone": "2024-05-15T00:00:00.000Z"
        },
        {
            "id": 11,
            "title": "plot4",
            "note": "",
            "boundary": "0103000020D20E0000010000000A00000066C78AB4F2BE2141E0AC6B274856014100961F555EBF2141602B15ED4D5601419911CF219CBF2141C0AEEB4EF855014146BCC717B9BF2141E00153770F58014187342C8B5CBF21418051F66E635801417A5AD02AD2BE214140C24A035C580141CF256A6A38BE2141605B70C65358014139BA0AAF48BE2141808D4AD8495701419D10B6F358BE214160CA2AEA3F56014166C78AB4F2BE2141E0AC6B2748560141",
            "bbox": "BOX(581404.2078410926 142015.03853546642,581596.5464457355 142092.4291807525)",
            "plotSize": 11879,
            "plotNumber": "652/2",
            "cadastralMunicipality": 329,
            "archived": false,
            "dateDone": "2024-05-16T00:00:00.000Z"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: insert job plots
### Method: POST
>```
>{{SERVER_URL}}/jobs/1/plots/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete job plots
### Method: DELETE
>```
>{{SERVER_URL}}/jobs/1/plots/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
## 📁 Collection: equipment 


## End-point: get all equipment for job
### Method: GET
>```
>{{SERVER_URL}}/jobs/1/equipment
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: insert job equipment
### Method: POST
>```
>{{SERVER_URL}}/jobs/1/equipment/14
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobEquipment": [
        {
            "id": 2,
            "job_id": 1,
            "equipment_id": 14
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete job equipment
### Method: DELETE
>```
>{{SERVER_URL}}/jobs/1/equipment/5
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all jobs
### Method: GET
>```
>{{SERVER_URL}}/invoices/4/jobs
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "jobs": [
        {
            "id": 1,
            "quantity": 10,
            "price": "21",
            "totalPrice": "210",
            "timeTaken": 25,
            "invoice_id": 4,
            "jobtype_id": 1,
            "jobType": {
                "id": 1,
                "name": "Baliranje",
                "quantityType": "price_per_piece",
                "price": 20
            },
            "totalCost": "37.30"
        },
        {
            "id": 7,
            "quantity": 600,
            "price": "30",
            "totalPrice": "300",
            "timeTaken": 0,
            "invoice_id": 4,
            "jobtype_id": 2,
            "jobType": {
                "id": 2,
                "name": "Trganje koruze",
                "quantityType": "price_per_hour",
                "price": 30
            },
            "totalCost": "0"
        },
        {
            "id": 2,
            "quantity": 5000,
            "price": "0.01",
            "totalPrice": "50",
            "timeTaken": 0,
            "invoice_id": 4,
            "jobtype_id": 4,
            "jobType": {
                "id": 4,
                "name": "Košnja trave",
                "quantityType": "price_per_area",
                "price": 15
            },
            "totalCost": "0"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get job by id
### Method: GET
>```
>{{SERVER_URL}}/jobs/1
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "job": {
        "id": 1,
        "quantity": 10,
        "price": "21",
        "totalPrice": "210",
        "timeTaken": 25,
        "invoice_id": 4,
        "jobtype_id": 1,
        "jobType": {
            "id": 1,
            "name": "Baliranje",
            "quantityType": "price_per_piece",
            "price": 20
        },
        "totalCost": "37.30"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: insert job
### Method: POST
>```
>{{SERVER_URL}}/invoices/1/jobs
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "quantity": 20,
    "timeTaken": 100,
    "jobtype_id": 1
}
```

### Response: 200
```json
{
    "job": {
        "id": 1,
        "quantity": 300,
        "price": "45.00",
        "totalPrice": "225",
        "timeTaken": 300,
        "invoice_id": 1,
        "jobtype_id": 4
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update job
### Method: PUT
>```
>{{SERVER_URL}}/jobs/4
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "quantity": 69
}
```

### Response: 200
```json
{
    "job": {
        "id": 4,
        "quantity": 69,
        "price": "20.29",
        "totalPrice": "1400.01",
        "timeTaken": 100,
        "invoice_id": 1,
        "jobtype_id": 1
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete job
### Method: DELETE
>```
>{{SERVER_URL}}/jobs/3
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all invoices
### Method: GET
>```
>{{SERVER_URL}}/invoices
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "invoices": [
        {
            "id": 4,
            "title": "INVOICE2",
            "note": "NOTE1",
            "started": "2024-05-13T00:00:00.000Z",
            "ended": "2024-05-15T00:00:00.000Z",
            "isPaid": false,
            "dueDate": "2024-05-15T00:00:00.000Z",
            "customer_id": 1,
            "issuer_id": 8,
            "issuer": {
                "id": 8,
                "name": "test90",
                "address": "test2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
                "isTaxpayer": true,
                "phone": "090909090",
                "taxNumber": "123456789",
                "iban": "123456789123",
                "email": "testtest",
                "defaultIssuer": true
            },
            "customer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "totalPrice": "267"
        },
        {
            "id": 3,
            "title": "TEST123",
            "note": "TEST2",
            "started": "2024-05-16T00:00:00.000Z",
            "ended": null,
            "isPaid": false,
            "dueDate": null,
            "customer_id": 1,
            "issuer_id": 1,
            "issuer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "customer": {
                "id": 1,
                "name": "TEST1",
                "address": "tu nekje",
                "accessToken": "false",
                "isTaxpayer": false,
                "phone": null,
                "taxNumber": null,
                "iban": null,
                "email": null,
                "defaultIssuer": false
            },
            "totalPrice": "0"
        }
    ]
}
```

### Response: 200
```json
{
    "invoices": [
        {
            "id": 6,
            "title": "Test",
            "note": "",
            "started": "2024-06-04T00:00:00.000Z",
            "ended": "2024-06-09T00:00:00.000Z",
            "isPaid": false,
            "dueDate": "2024-06-21T00:00:00.000Z",
            "customer_id": 8,
            "issuer_id": 9,
            "issuer": {
                "id": 9,
                "name": "test2",
                "address": "TEST2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b01",
                "isTaxpayer": true,
                "phone": "90909909",
                "taxNumber": "12345678",
                "iban": "123456789123",
                "email": "mailtest@mail",
                "defaultIssuer": false
            },
            "customer": {
                "id": 8,
                "name": "test93",
                "address": "test2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
                "isTaxpayer": true,
                "phone": "090909090",
                "taxNumber": "123456789",
                "iban": "123456789123",
                "email": "testtest",
                "defaultIssuer": true
            },
            "totalPrice": "350"
        },
        {
            "id": 7,
            "title": "AAAAA",
            "note": "",
            "started": "2024-05-07T00:00:00.000Z",
            "ended": "2024-06-06T00:00:00.000Z",
            "isPaid": false,
            "dueDate": "2024-06-05T00:00:00.000Z",
            "customer_id": 9,
            "issuer_id": 8,
            "issuer": {
                "id": 8,
                "name": "test93",
                "address": "test2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
                "isTaxpayer": true,
                "phone": "090909090",
                "taxNumber": "123456789",
                "iban": "123456789123",
                "email": "testtest",
                "defaultIssuer": true
            },
            "customer": {
                "id": 9,
                "name": "test2",
                "address": "TEST2",
                "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b01",
                "isTaxpayer": true,
                "phone": "90909909",
                "taxNumber": "12345678",
                "iban": "123456789123",
                "email": "mailtest@mail",
                "defaultIssuer": false
            },
            "totalPrice": "532.75"
        }
    ]
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete invoice
### Method: DELETE
>```
>{{SERVER_URL}}/invoices/3
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "invoice": {
        "id": 2,
        "title": "NOVO",
        "note": "fsdfsdfsd",
        "started": "2024-05-16T00:00:00.000Z",
        "ended": "2024-05-20T00:00:00.000Z",
        "isPaid": true,
        "dueDate": "2024-05-19T00:00:00.000Z",
        "customer_id": 2,
        "issuer_id": 1,
        "issuer": {
            "id": 1,
            "name": "PETROL d.d., Ljubljana",
            "address": "Dunajska cesta 50, Ljubljana, 1000 Ljubljana",
            "accessToken": "SeljakiAwesome",
            "isTaxpayer": true,
            "phone": "031245123",
            "taxNumber": "si80267432",
            "iban": "SI56 0292 3002 0267 126",
            "email": "podpora.strankam@petrol.si",
            "defaultIssuer": false
        },
        "customer": {
            "id": 2,
            "name": "Test firma 3",
            "address": "Vičava 1, 2273 Ptuj",
            "accessToken": "ddd26b6e-83a1-4846-9ad6-db4da6157aac",
            "isTaxpayer": false,
            "phone": "01265213",
            "taxNumber": null,
            "iban": null,
            "email": "testmail@test.com",
            "defaultIssuer": true
        }
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get all plots for invoice geojson
### Method: GET
>```
>{{SERVER_URL}}/invoices/4/geoJson
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "plots": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.061,
                                46.4142
                            ],
                            [
                                16.0611,
                                46.4149
                            ],
                            [
                                16.0612,
                                46.4154
                            ],
                            [
                                16.0613,
                                46.4159
                            ],
                            [
                                16.0613,
                                46.4159
                            ],
                            [
                                16.0614,
                                46.4164
                            ],
                            [
                                16.0616,
                                46.4169
                            ],
                            [
                                16.0618,
                                46.4173
                            ],
                            [
                                16.0607,
                                46.4175
                            ],
                            [
                                16.0607,
                                46.4174
                            ],
                            [
                                16.0607,
                                46.4173
                            ],
                            [
                                16.0606,
                                46.4167
                            ],
                            [
                                16.0605,
                                46.4157
                            ],
                            [
                                16.0605,
                                46.4154
                            ],
                            [
                                16.0603,
                                46.4142
                            ],
                            [
                                16.061,
                                46.4142
                            ]
                        ]
                    ]
                },
                "plot": {
                    "id": 10,
                    "title": "plot3",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581564.7523645791,
                                    142159.32383939717
                                ],
                                [
                                    581571.3960334861,
                                    142237.23014119454
                                ],
                                [
                                    581578.3377617815,
                                    142292.90698097646
                                ],
                                [
                                    581585.2793432453,
                                    142348.5838350244
                                ],
                                [
                                    581585.2793432453,
                                    142348.5838350244
                                ],
                                [
                                    581592.2207778752,
                                    142404.26070333365
                                ],
                                [
                                    581606.8491795328,
                                    142460.0407657018
                                ],
                                [
                                    581621.6265169455,
                                    142504.70612757467
                                ],
                                [
                                    581536.7707451652,
                                    142525.8009594865
                                ],
                                [
                                    581536.9198139859,
                                    142514.68621535692
                                ],
                                [
                                    581537.0688825566,
                                    142503.57147141453
                                ],
                                [
                                    581530.2761466438,
                                    142436.77991939615
                                ],
                                [
                                    581524.0793803576,
                                    142325.5294187134
                                ],
                                [
                                    581524.5264882236,
                                    142292.18519696966
                                ],
                                [
                                    581510.9399101345,
                                    142158.60219004937
                                ],
                                [
                                    581564.7523645791,
                                    142159.32383939717
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581510.9399101345 142158.60219004937,581621.6265169455 142525.8009594865)",
                    "plotSize": 22048,
                    "plotNumber": "453",
                    "cadastralMunicipality": 329,
                    "archived": false
                },
                "job": {
                    "id": 1,
                    "quantity": 10,
                    "price": 21,
                    "totalPrice": 210,
                    "timeTaken": 25,
                    "invoice_id": 4,
                    "jobtype_id": 1
                },
                "dateDone": "2024-05-15T00:00:00.000Z"
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0601,
                                46.413
                            ],
                            [
                                16.0608,
                                46.413
                            ],
                            [
                                16.0612,
                                46.4129
                            ],
                            [
                                16.0614,
                                46.4135
                            ],
                            [
                                16.0608,
                                46.4136
                            ],
                            [
                                16.0599,
                                46.4136
                            ],
                            [
                                16.0589,
                                46.4136
                            ],
                            [
                                16.059,
                                46.4133
                            ],
                            [
                                16.0591,
                                46.413
                            ],
                            [
                                16.0601,
                                46.413
                            ]
                        ]
                    ]
                },
                "plot": {
                    "id": 11,
                    "title": "plot4",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581497.352621299,
                                    142025.01924834307
                                ],
                                [
                                    581551.1662566066,
                                    142025.74076303374
                                ],
                                [
                                    581582.0660329341,
                                    142015.03853546642
                                ],
                                [
                                    581596.5464457355,
                                    142081.93326379266
                                ],
                                [
                                    581550.2718216338,
                                    142092.4291807525
                                ],
                                [
                                    581481.0836208605,
                                    142091.50160743482
                                ],
                                [
                                    581404.2078410926,
                                    142090.47189399134
                                ],
                                [
                                    581412.3418787188,
                                    142057.23061094806
                                ],
                                [
                                    581420.4759984199,
                                    142023.98933942895
                                ],
                                [
                                    581497.352621299,
                                    142025.01924834307
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581404.2078410926 142015.03853546642,581596.5464457355 142092.4291807525)",
                    "plotSize": 11879,
                    "plotNumber": "652/2",
                    "cadastralMunicipality": 329,
                    "archived": false
                },
                "job": {
                    "id": 1,
                    "quantity": 10,
                    "price": 21,
                    "totalPrice": 210,
                    "timeTaken": 25,
                    "invoice_id": 4,
                    "jobtype_id": 1
                },
                "dateDone": "2024-05-16T00:00:00.000Z"
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0552,
                                46.4122
                            ],
                            [
                                16.0551,
                                46.4124
                            ],
                            [
                                16.0551,
                                46.4127
                            ],
                            [
                                16.0551,
                                46.4131
                            ],
                            [
                                16.0553,
                                46.4139
                            ],
                            [
                                16.0553,
                                46.4143
                            ],
                            [
                                16.0553,
                                46.4143
                            ],
                            [
                                16.0546,
                                46.4143
                            ],
                            [
                                16.0546,
                                46.4143
                            ],
                            [
                                16.0545,
                                46.4138
                            ],
                            [
                                16.0545,
                                46.4135
                            ],
                            [
                                16.0544,
                                46.4134
                            ],
                            [
                                16.0544,
                                46.413
                            ],
                            [
                                16.0544,
                                46.4127
                            ],
                            [
                                16.0544,
                                46.4123
                            ],
                            [
                                16.0543,
                                46.4123
                            ],
                            [
                                16.0543,
                                46.4122
                            ],
                            [
                                16.0543,
                                46.4122
                            ],
                            [
                                16.0543,
                                46.4122
                            ],
                            [
                                16.0543,
                                46.4121
                            ],
                            [
                                16.0552,
                                46.4122
                            ]
                        ]
                    ]
                },
                "plot": {
                    "id": 14,
                    "title": "Njiva aaaa",
                    "note": "To je opisssssssssss",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581121.8434268606,
                                    141931.06409646664
                                ],
                                [
                                    581113.8591139475,
                                    141953.19100881834
                                ],
                                [
                                    581113.4143056031,
                                    141986.53521637153
                                ],
                                [
                                    581112.8212243271,
                                    142030.99416241702
                                ],
                                [
                                    581127.0101224467,
                                    142120.11718951166
                                ],
                                [
                                    581126.4169167788,
                                    142164.57614447642
                                ],
                                [
                                    581126.4169167788,
                                    142164.57614447642
                                ],
                                [
                                    581072.6045559822,
                                    142163.8583742557
                                ],
                                [
                                    581072.6045559822,
                                    142163.8583742557
                                ],
                                [
                                    581065.6580200453,
                                    142108.1821806226
                                ],
                                [
                                    581066.1025835956,
                                    142074.83796653617
                                ],
                                [
                                    581058.563164272,
                                    142063.62073873635
                                ],
                                [
                                    581059.1558549729,
                                    142019.16178994812
                                ],
                                [
                                    581059.6003703875,
                                    141985.81758033764
                                ],
                                [
                                    581060.1930541256,
                                    141941.3586368328
                                ],
                                [
                                    581052.5052928253,
                                    141941.25615621824
                                ],
                                [
                                    581052.6534490825,
                                    141930.14142079558
                                ],
                                [
                                    581052.6534490825,
                                    141930.14142079558
                                ],
                                [
                                    581052.6534490825,
                                    141930.14142079558
                                ],
                                [
                                    581052.8016050912,
                                    141919.02668556198
                                ],
                                [
                                    581121.8434268606,
                                    141931.06409646664
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581052.5052928253 141919.02668556198,581127.0101224467 142164.57614447642)",
                    "plotSize": 13546,
                    "plotNumber": "1265",
                    "cadastralMunicipality": 329,
                    "archived": false
                },
                "job": {
                    "id": 7,
                    "quantity": 600,
                    "price": 30,
                    "totalPrice": 300,
                    "timeTaken": 0,
                    "invoice_id": 4,
                    "jobtype_id": 2
                },
                "dateDone": "2024-05-14T00:00:00.000Z"
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0657,
                                46.402
                            ],
                            [
                                16.0658,
                                46.402
                            ],
                            [
                                16.0659,
                                46.402
                            ],
                            [
                                16.0657,
                                46.4025
                            ],
                            [
                                16.0657,
                                46.4024
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0656,
                                46.4021
                            ],
                            [
                                16.0657,
                                46.402
                            ]
                        ]
                    ]
                },
                "plot": {
                    "id": 4,
                    "title": "test",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ],
                                [
                                    581952.0230268631,
                                    140808.28859928716
                                ],
                                [
                                    581959.7122344008,
                                    140808.39219969139
                                ],
                                [
                                    581943.5851520284,
                                    140863.75858164858
                                ],
                                [
                                    581943.7348859881,
                                    140852.64386666194
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581936.4948928506,
                                    140819.19614189118
                                ],
                                [
                                    581944.3338193133,
                                    140808.18500860408
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(581936.4948928506 140808.18500860408,581959.7122344008 140863.75858164858)",
                    "plotSize": 598,
                    "plotNumber": "1581",
                    "cadastralMunicipality": 329,
                    "archived": false
                },
                "job": {
                    "id": 1,
                    "quantity": 10,
                    "price": 21,
                    "totalPrice": 210,
                    "timeTaken": 25,
                    "invoice_id": 4,
                    "jobtype_id": 1
                },
                "dateDone": "2024-05-15T00:00:00.000Z"
            },
            {
                "type": "Feature",
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                            [
                                16.0544,
                                46.4127
                            ],
                            [
                                16.0544,
                                46.413
                            ],
                            [
                                16.0544,
                                46.4134
                            ],
                            [
                                16.0502,
                                46.4135
                            ],
                            [
                                16.0502,
                                46.4131
                            ],
                            [
                                16.0502,
                                46.4131
                            ],
                            [
                                16.0502,
                                46.4131
                            ],
                            [
                                16.0502,
                                46.4128
                            ],
                            [
                                16.0544,
                                46.4127
                            ]
                        ]
                    ]
                },
                "plot": {
                    "id": 18,
                    "title": "Njiva 21",
                    "note": "",
                    "boundary": {
                        "type": "Polygon",
                        "crs": {
                            "type": "name",
                            "properties": {
                                "name": "EPSG:3794"
                            }
                        },
                        "coordinates": [
                            [
                                [
                                    581059.6003703875,
                                    141985.81758033764
                                ],
                                [
                                    581059.1558549729,
                                    142019.16178994812
                                ],
                                [
                                    581058.563164272,
                                    142063.62073873635
                                ],
                                [
                                    580735.5360902329,
                                    142070.43966970127
                                ],
                                [
                                    580736.1264205606,
                                    142025.98071728833
                                ],
                                [
                                    580736.1264205606,
                                    142025.98071728833
                                ],
                                [
                                    580736.1264205606,
                                    142025.98071728833
                                ],
                                [
                                    580736.5691657058,
                                    141992.63650495838
                                ],
                                [
                                    581059.6003703875,
                                    141985.81758033764
                                ]
                            ]
                        ]
                    },
                    "bbox": "BOX(580735.5360902329 141985.81758033764,581059.6003703875 142070.43966970127)",
                    "plotSize": 25126,
                    "plotNumber": "495/2",
                    "cadastralMunicipality": 328,
                    "archived": false
                },
                "job": {
                    "id": 1,
                    "quantity": 10,
                    "price": 21,
                    "totalPrice": 210,
                    "timeTaken": 25,
                    "invoice_id": 4,
                    "jobtype_id": 1
                },
                "dateDone": "2024-05-22T00:00:00.000Z"
            }
        ]
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: insert invoice
### Method: POST
>```
>{{SERVER_URL}}/invoices
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "Delot4543ter",
    "note": "fsdfsdfsd",
    "started": "2024-05-16",
    "customer_id": 2,
    "issuer_id": 1
}
```

### Response: 200
```json
{
    "invoice": {
        "id": 2,
        "title": "Delot4543ter",
        "note": "fsdfsdfsd",
        "started": "2024-05-16T00:00:00.000Z",
        "ended": null,
        "isPaid": false,
        "dueDate": null,
        "customer_id": 2,
        "issuer_id": 1,
        "issuer": {
            "id": 1,
            "name": "PETROL d.d., Ljubljana",
            "address": "Dunajska cesta 50, Ljubljana, 1000 Ljubljana",
            "accessToken": "SeljakiAwesome",
            "isTaxpayer": true,
            "phone": "031245123",
            "taxNumber": "si80267432",
            "iban": "SI56 0292 3002 0267 126",
            "email": "podpora.strankam@petrol.si",
            "defaultIssuer": false
        },
        "customer": {
            "id": 2,
            "name": "Test firma 3",
            "address": "Vičava 1, 2273 Ptuj",
            "accessToken": "ddd26b6e-83a1-4846-9ad6-db4da6157aac",
            "isTaxpayer": false,
            "phone": "01265213",
            "taxNumber": null,
            "iban": null,
            "email": "testmail@test.com",
            "defaultIssuer": true
        }
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update invoice
### Method: PUT
>```
>{{SERVER_URL}}/invoices/2
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json
{
    "title": "NOVO",
    "ended": "2024-05-20",
    "isPaid": true,
    "dueDate": "2024-05-19"
}
```

### Response: 200
```json
{
    "invoice": {
        "id": 2,
        "title": "NOVO",
        "note": "fsdfsdfsd",
        "started": "2024-05-16T00:00:00.000Z",
        "ended": "2024-05-20T00:00:00.000Z",
        "isPaid": true,
        "dueDate": "2024-05-19T00:00:00.000Z",
        "customer_id": 2,
        "issuer_id": 1,
        "issuer": {
            "id": 1,
            "name": "PETROL d.d., Ljubljana",
            "address": "Dunajska cesta 50, Ljubljana, 1000 Ljubljana",
            "accessToken": "SeljakiAwesome",
            "isTaxpayer": true,
            "phone": "031245123",
            "taxNumber": "si80267432",
            "iban": "SI56 0292 3002 0267 126",
            "email": "podpora.strankam@petrol.si",
            "defaultIssuer": false
        },
        "customer": {
            "id": 2,
            "name": "Test firma 3",
            "address": "Vičava 1, 2273 Ptuj",
            "accessToken": "ddd26b6e-83a1-4846-9ad6-db4da6157aac",
            "isTaxpayer": false,
            "phone": "01265213",
            "taxNumber": null,
            "iban": null,
            "email": "testmail@test.com",
            "defaultIssuer": true
        }
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get by id Copy
### Method: GET
>```
>{{SERVER_URL}}/invoices/4
>```
### Headers

|Content-Type|Value|
|---|---|
|x-auth-token|{{TOKEN}}|


### Body (**raw**)

```json

```

### Response: 200
```json
{
    "invoice": {
        "id": 4,
        "title": "INVOICE2",
        "note": "NOTE1",
        "started": "2024-05-13T00:00:00.000Z",
        "ended": "2024-05-15T00:00:00.000Z",
        "isPaid": false,
        "dueDate": "2024-05-15T00:00:00.000Z",
        "customer_id": 1,
        "issuer_id": 8,
        "issuer": {
            "id": 8,
            "name": "test90",
            "address": "test2",
            "accessToken": "f18f6b4f-d999-4390-8984-b597d4205b09",
            "isTaxpayer": true,
            "phone": "090909090",
            "taxNumber": "123456789",
            "iban": "123456789123",
            "email": "testtest",
            "defaultIssuer": true
        },
        "customer": {
            "id": 1,
            "name": "TEST1",
            "address": "tu nekje",
            "accessToken": "false",
            "isTaxpayer": false,
            "phone": null,
            "taxNumber": null,
            "iban": null,
            "email": null,
            "defaultIssuer": false
        },
        "totalPrice": "267"
    }
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
_________________________________________________
Powered By: [postman-to-markdown](https://github.com/bautistaj/postman-to-markdown/)
