This app uses the following api routes to dynamically update the page with current information stored in the database.

## Users

- An unregistered user can signup and login for an account.
  - Signup POST `/users`
  - Login POST `/session`

## Mods

- A registered user will see all material associated with the mod they are a part of. They can also view other mod material.
  - GET ALL `/api/mods`
  - POST `/api/mods`
  - GET SINGLE `/api/mods/modId
  - PATCH `/api/mods/modId`
  - DELETE `/api/mods/modId`