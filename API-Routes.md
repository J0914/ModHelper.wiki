This app uses the following api routes to dynamically update the page with current information stored in the database.

## Users

- An unregistered user can signup and login for an account.
  - Signup POST `/users`
  - Login POST `/session`

## Mods

- A registered user will see all material associated with the mod they are a part of. They can also view other mod material, as well as create, edit, and delete a mod.
  - GET ALL `/api/mods`
  - POST `/api/mods`
  - GET SINGLE `/api/mods/modId`
  - PATCH `/api/mods/modId`
  - DELETE `/api/mods/modId`

## Weeks

- A registered user can view all weeks associated with the mod they've selected. They can create a new week, edit a week, and delete a week.
  - GET ALL FOR MOD `/api/mods/modId`
  - GET SINGLE `/api/weeks/weekId`
  - POST `/api/weeks`
  - PATCH `/api/weeks/weekId`
  - DELETE `/api/weeks/weekId`

## Days

- A registered user can view all days associated with the week they've selected as well as any links associated with that day. They can also add new days, edit a day, or delete a day. 
  - GET ALL FOR WEEK `/api/mods/weeks/weekId`
  - GET SINGLE `/api/days/dayId`
  - POST `/api/days`
  - PATCH `/api/days/dayId`
  - DELETE `/api/days/dayId`

## Day Links
- A registered user can create, edit, or delete a Day Link.
  - POST `/api/dayLinks`
  - PATCH `/api/dayLinks/dayLinkId`
  - DELETE `/api/dayLinks/dayLinkId`

## Projects

- A registered user can view all projects associated with the mod/week/day they've selected as well as any project links or project walkthrus associated with that project. They can also create, edit and delete a project.
  - GET MOD PROJECTS `/api/mods/modId`
  - GET WEEK PROJECTS `/api/weeks/weekId`
  - GET DAY PROJECTS `/api/days/dayId`
  - GET SINGLE `/api/projects/projectId`
  - POST `/api/projects`
  - PATCH `/api/projects/projectId`
  - DELETE `/api/projects/projectId`

## Project Links
- A registered user can create, edit or delete a Project Link.
  - POST `/api/projectLinks`
  - PATCH `/api/projectLinks/projectLinkId`
  - DELETE`/api/projectLinks/projectLinkId`

## Project Walkthrus
- A registered user can create, edit or delete a Project Walkthru.
  - POST `/api/projectWalkthrus`
  - PATCH `/api/projectWalkthrus/projectWalkthruId`
  - DELETE`/api/projectWalkthrus/projectWalkthruId`

## Meetings
- A registered user can create, view, edit, or delete a meeting.
  - GET `/api/users/userId/meetings`
  - POST `/api/meetings`
  - PATCH `/api/meetings/meetingId`
  - DELETE `/api/meetings/meetingId`











