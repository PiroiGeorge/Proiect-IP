
REGISTER
POST /auth/register

Body:
{
  "username": "geo",
  "email": "geo@test.com",
  "password": "parola123"
}

Response:
{
  "message": "User created",
  "user": { "id": 1, "username": "geo", "email": "geo@test.com" }
}

------------------------------------------------------------------------------
LOGIN
POST /auth/login

Body:
{
  "email": "geo@test.com",
  "password": "parola123"
}

Response:
{
  "message": "Login successful",
  "token": "JWT_TOKEN",
  "user": { "id": 1, "username": "geo", "email": "geo@test.com" }
}



---------------------------------------------------------------------------------
HEADERE NECESARE PENTRU RUTE PROTEJATE

Authorization: Bearer JWT_TOKEN

-----------------------------------------------------------------------------------------
GET USER PROFILE
GET /user/me  (ruta protejata)

Headers:
Authorization: Bearer JWT_TOKEN

Response:
{
  "id": 1,
  "username": "geo",
  "email": "geo@test.com",
  "xp": 0,
  "level": 0
}

----------------------------------------------------------------------------------
UPDATE PROFILE
PUT /user/update  (ruta protejata)

Body:
{
  "username": "geo2",
  "email": "geo2@test.com",
  "newPassword": "parolaNoua123"   // optional
}

Response:
{
  "message": "Profile updated successfully",
  "user": {
    "id": 1,
    "username": "geo2",
    "email": "geo2@test.com",
    "xp": 0
  }
}

----------------------------------------------------------------------------------
FORGOT PASSWORD
POST /auth/forgot-password

Body:
{
  "email": "geo@test.com"
}

Response:
{
  "message": "Password reset link sent ",
  "token": "RESET_TOKEN"
}



--------------------------------------------------------------------------------------------------
RESET PASSWORD
POST /auth/reset-password

Body:
{
  "token": "RESET_TOKEN",
  "newPassword": "parolaNoua123"
}

Response:
{
  "message": "Password reset successfully"
}


