# 1. How to use
### You must have mariaDB, JAVA >= 8 and Flask

## (1) src/main/resources/application.yml Edit url, username, and password
### https://github.com/Graduation-project-group-2/UFriends-server.git

<img width="398" alt="image" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/deba81ea-9248-4b93-97ea-8cedb0480729">

## (2) Make .env file and set
### https://github.com/Graduation-project-group-2/UFriends-chatbot.git

<img width="702" alt="image" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/2b5a23bd-d8cb-4e14-bac0-c4b181e6856d">

## (3) UFriends-chatbot: Start flask app
<pre>
<code>
[python_path] -m flask run
</code>
</pre>

## (4) UFriends-server: Start springboot app

## (5) USE IT!!

### JOIN
<img width="674" alt="스크린샷 2023-05-22 오후 3 22 48" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/38b846a0-be69-456f-80ed-7b969eae56d6">

### LOGIN
<img width="566" alt="스크린샷 2023-05-22 오후 3 22 54" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/a6177785-d33e-4b0c-972c-c8de15f520ca">

### CHAT TO U-FRIENDS
<img width="613" alt="스크린샷 2023-05-22 오후 3 23 01" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/4b0878d9-a32c-4a9c-9bb4-185ca66b0828">
<img width="534" alt="스크린샷 2023-05-22 오후 3 24 57" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/3714f2de-09a0-440b-b39b-8a6fe036cc72">
<img width="451" alt="스크린샷 2023-05-22 오후 3 25 05" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/4c956780-d228-4495-81c3-d35349f8db83">
<img width="837" alt="스크린샷 2023-05-22 오후 3 25 13" src="https://github.com/Graduation-project-group-2/UFriends-client/assets/75434746/90969787-bf4e-42b0-abf3-389bfa093e75">


# 2. API DOCUMENT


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




