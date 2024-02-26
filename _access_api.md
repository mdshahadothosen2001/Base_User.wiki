## See all Base_User provides APIs
0. GET method 'http://localhost:8000/user/' API for see all APIs.

If you set email and email-app password in email_host_data then sent otp and recovery password to user email. Otherwise can see at terminal.

1. POST method `http://localhost:8000/user/register/` API for create user account with:
```bash
{
    "phone_number":01.........,
    "email":"....",
    "first_name":"...",
    "last_name":"....",
    "password":"....."
}
```
2. PATCH method `http://localhost:8000/user/activate/` API for user account activation with:
```bash
    "email":"..",
    "otp":...
```

3. POST method `http://localhost:8000/user/token/` API for obtain access token with:
```bash
{
  "phone_number":"01...",
  "password":"..."
}
```

4. POST method `http://localhost:8000/user/token/refresh/` API for obtain access token with:
```bash
{
  "refresh":"...."
}
```
5. GET method `http://localhost:8000/user/token/login/` API for authentication with token:

6. PATCH method `http://localhost:8000/user/password/reset/` API for change password when user is login with:
```bash
    "new_password":".."
```
7. PATCH method `http://localhost:8000/user/password/forgotten/` API for recover password when forgotten password recover with:
```bash
    "phone_number":"...",
    "email":".."
```
8. POST method `http://localhost:8000/otp/resend/` API for resend OTP when timeout of previous OTP then resend with:
```bash
    "email":"....."
```
9. PATCH method `http://localhost:8000/user/profile/update/` API for update user profile with changeable field or fields:
```bash
    "first_name":"..."
```
or
```bash
    "first_name":"....",
    "last_name":".....",
    "gender":"........"
```