## 1. How to use
### You must have mariaDB, JAVA >= 8 and Flask

### src/main/resources/application.yml Edit url, username, and password

<img width="398" alt="image" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/deba81ea-9248-4b93-97ea-8cedb0480729">


## 2. API DOCUMENT


FUNC | URL | METHOD | PARAMETER | BODY
-- | -- | -- | -- | -- |
Check Email Duplicate | /api/user/email | GET | email | |
Check Nickname Duplicate | /api/user/nickname | GET | nickname | |
Register | /api/user/join | POST | | nickname, email, password |
Login | /api/usr/login | POST | | email, password |
Auth user by email, nickname | /api/user/checkUser | GET | email, nickname | |
Change password after login or auth | /api/user/password | PUT | | email, password |
User info | /api/user/myAccount | GET | userId | |
Delete user | /api/user/{userId} | DELETE
Chat to U-Friends | /api/chat | GET | userId, prompt | |




