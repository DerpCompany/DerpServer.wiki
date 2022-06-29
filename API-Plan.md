## Details
prefix: api/

Profile(username, avatarImg, bio)

Account(username, email, role, password)

Role

SubRole

## Public 
GET /profile/{id} ProfileRes

GET /profile/username/{username} ProfileRes

GET /profile List<ProfileRes>

POST /account AccountReq | AccountRes <--- create account with username, email, password

## Authenticated
GET /profile/role/{role} List<ProfileRes> <- all users with role. Filtered list of profiles by role

PUT /account/{id} AccountReq| AccountRes <--- change username, email, password

## Admin
DELETE /account/{id}

PUT /account/{id}/role/ RoleReq | AccountRes

POST /subrole SubRoleReq | SubRoleRes

PUT /subrole SubRoleReq | SubRoleRes

DELETE /subrole SubRoleReq | SubRoleRes

GET /profile/subrole/{subrole} List<ProfileRes> <- all users with subrole. Filtered list of profiles by subrole

PUT /subrole/{subrole}/profile/{id}

DELETE /subrole/{subrole}/profile/{id} 