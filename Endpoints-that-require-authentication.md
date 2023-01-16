### NEW PASSWORD

Methode : POST <br>
URL : /newpassword <br>

Description : <br>
Allows you to change your current password to ones of your choice.

REQUEST BODY : <br>
{<br>
  "password" = "newpassword"<br>
}<br>



### EXERCICE LISTE

Method : GET <br>
URL : /liste_exercice<br>

Description :
 This endpoint allows you to get all the exercises available in the applications.<br>
 Their IDs allow you to save them to your own list.<br>


RESPONSE : <br>
{<br>
        "id": 1,<br>
        "name": "2 Handed Kettlebell Swing",<br>
        "categorie": "Abs",<br>
        "currentWeight": 0,<br>
        "muscle": "",<br>
        "description": "<p>Two Handed Russian Style Kettlebell swing</p>",<br>
        "history": null<br>
 }<br>

As an example this is the first exercise in the list that this endpoint will return to you. It will return you in total more than 200 exercises.<br>

### SAVE EXO

Method : POST <br>
URL :  /save_exo?id=1 <br>

Description : <br>
This endpoint allows you to save an exos of "exercise_list" in your own list, to be able to use it later.<br>

### GET EXERCICE 

Method : GET <br>
URL : /exercice <br>

Descritpion : <br>
This endpoint will return your complete exercise list saved in your personal list.<br>

RESPONSE : <br>
[<br>
{<br>
        "id": 1,<br>
        "name": "2 Handed Kettlebell Swing",<br>
        "categorie": "Abs",<br>
        "currentWeight": 0,<br>
        "muscle": "",<br>
        "description": "<p>Two Handed Russian Style Kettlebell swing</p>",<br>
        "history": {}<br>
    }<br>
]<br>


### POST EXERCICE 

Method : POST <br>
URL : /exercice<br>

Description : <br>
Allows you to update your evolutions in a chosen exos. <br>

REQUEST BODY : <br>
{<br>
  "id" = 3,<br>
  "weight" = 4<br>
}<br>

### CATEGORY 

Method : GET <br>
URL :  /category <br>

Description : <br>
Allow you to retrieve all exercise categories that are present in the application <br> 

RESPONSE : <br>
{ <br>
  "category": <br>
   [ <br>
    { <br>
    "name"= "chest" <br>
    }, <br>
    { <br>
    "name"="legs" <br>
    } <br>
   ] <br>
} <br>

