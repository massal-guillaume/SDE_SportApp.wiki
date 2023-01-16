Welcome to the SDE_SportApp wiki!



## Endpoint : 
For the moment this project has not been put online, so it will only work locally on your machine.
Base URL : http://localhost:8081

# REGISTER 

Methode : Post
URL : /register

Description : 
This endpoint allow you to register on the app. A unique email and username must be given.
 After entering valid identifiers, you will receive an email to confirm your registration.

REQUEST BODY  : 
{       "email": "example@gmail.com",
        "username" : "example",
        "password" : "1234"
}

RESPONSE : 
{   "email": "example@gmail.com",
    "username": "example"
}
The apps send your email and your username to confirm your registration.

## LOGIN 

Post : /login
{
  "username" : "example, 
  "password" : "1234"

}

Response : 

{
    "access-token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.MDgxL2xvZ2luIiwiZXhwIjoxNjczOTUyMDYwfQ.A52pATOGd-e9UGTWztlaatfvUP_0lNuzIVHia6ZhZQk"
}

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

