# Welcome to the SDE_SportRecap App wiki!

You will be able to find a detailed description of each endpoint of the application.<br>

For the moment this project has not been put online, so it will only work locally on your machine.<br>
Base URL : http://localhost:8081


## Endpoint not requiring authentication : 

### REGISTER 

Methode : Post <br>
URL : /register <br>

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
The apps send your email and your username to confirm your registration. <br>
You will also receive an email to confirm your account.

### LOGIN 

Methode : Post <br>
URL : /login <br>

Description : 
This endpoint allows you to log into the application if you are registered and your account is confirmed.<br>
You will receive an authentication token that you can use to access your personal data on the app

REQUEST BODY :
{<br> 
  "username" : "example, <br> 
  "password" : "1234"<br> 
}

RESPONSE : <br>
{ <br>
    "access-token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.MDgxL2xvZ2luIiwiZXhwIjoxNjczOTUyMDYwfQ.A52pATOGd-e9UGTWztlaatfvUP_0lNuzIVHia6ZhZQk"<br>
}<br>
This is an exemple of the AUTH token that you will receive after a successful login.

### CONFIRMATION

Methode : Post<br>
URL : /confirmation?token="tokenexample"<br>

Description : <br>
This endpoint is used to validate your account. It is necessary to have a token that is linked to your account to validate the registration.<br>
This token can only be found as a link in the confirmation email sent to you.<br>

RESPONSE : <br>

You will be redirected to a page that will tell you that your registration has been validated. <br>


### RECONFIRMATION

Methode : POST <br>
URL : /reconfirmation?email="example@gmail.com" <br>

Description : <br>
If you have lost the confirmation email or your link has expired, this endpoint allows you to request a new one.<br>

Response : <br>
{<br>
  "email": "example@gmail.com",<br>
   "username": "example"<br>
}<br>

The apps send your email and your username to confirm that you will receive a new confirmation email.<br>

### RESET PASSWORD REQUEST

Methode : GET<br>
URL : /resetpasswordRequest?email="example@gmail.com"<br>

Description : <br>
This endpoint is used to make a request to reset its password.<br>
An email will be sent to your mailbox to confirm this action.<br>


### RESET PASSWORD 

Methode : GET <br>
URL : /resetpassword?token="secretToken" <br>

Description : <br>
This endpoint is used to replace your password with a new password, given by the app.<br> 
It is necessary to have a token that is linked to your account to access this endpoint.<br>
This token can only be found as a link in the email sent to you.<br>

RESPONSE : <br> 
Second mail with your new password. You can now connect with this password and use <br>
the endpoint /newpassword to change this password<br>

