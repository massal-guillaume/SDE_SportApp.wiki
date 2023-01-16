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

