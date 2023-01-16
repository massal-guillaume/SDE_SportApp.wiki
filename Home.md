# Welcome to the SDE_SportApp wiki!

You will be able to find a detailed description of each endpoint of the application.<br>

For the moment this project has not been put online, so it will only work locally on your machine.<br>
Base URL : http://localhost:8081


## Endpoint not requiring authentication : 

### REGISTER 

Methode : Post
URL : /register

Description : <br>
This endpoint allow you to register on the app. A unique email and username must be given.<br>
After entering valid identifiers, you will receive an email to confirm your registration.

REQUEST BODY  : <br>
{<br>    "email": "example@gmail.com",<br> 
        "username" : "example",<br> 
        "password" : "1234"<br> 
}

RESPONSE : <br>
{ <br>  "email": "example@gmail.com",<br> 
    "username": "example"<br> 
}<br> 
<br>
The apps send your email and your username to confirm your registration.
You will also receive an email to confirm your account.

### LOGIN 

Methode : Post
URL : /login

Description : 
This endpoint allows you to log into the application if you are registered and your account is confirmed.
You will receive an authentication token that you can use to access your personal data on the app

REQUEST BODY :
{<br> 
  "username" : "example, <br> 
  "password" : "1234"<br> 
}

RESPONSE : 
{
    "access-token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.MDgxL2xvZ2luIiwiZXhwIjoxNjczOTUyMDYwfQ.A52pATOGd-e9UGTWztlaatfvUP_0lNuzIVHia6ZhZQk"
}
This is an exemple of the AUTH token that you will receive after a successful login.

## RECONFIRMATION

Post : /reconfirmation?email="example@gmail.com"

Response : 
{
  "email": "example@gmail.com",
   "username": "example"
}

## /resetpasswordRequest 

Get /resetpasswordRequest?email="example@gmail.com"

Response 
{
  "An Email have been send on your mailbox with your new password"
}

## ENDPOINT That need AUTH TOKEN : 

## NewPassword
POST /newpassword
{
  "password" = "newpassword"
}

## liste_exercice

GET /liste_exercice

Response : 
{
        "id": 1,
        "name": "2 Handed Kettlebell Swing",
        "categorie": "Abs",
        "currentWeight": 0,
        "muscle": "",
        "description": "<p>Two Handed Russian Style Kettlebell swing</p>",
        "history": null
 }

## Save EXO 

POST /save_exo?id=3


## EXERCICE

GET /exercice

RESPONSE : 
[
{
        "id": 1,
        "name": "2 Handed Kettlebell Swing",
        "categorie": "Abs",
        "currentWeight": 0,
        "muscle": "",
        "description": "<p>Two Handed Russian Style Kettlebell swing</p>",
        "history": {}
    }
]

POST /exercice
{
  "id" = 3,
  "weight" = 4

}

## Category 

GET /category 

Response : 
{
  "category":
   [
    {
    "name"= "chest"
    },
    {
    "name"="legs"
    }
  
   ]

}

