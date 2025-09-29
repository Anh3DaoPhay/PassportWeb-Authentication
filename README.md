### passport_local_web.js

## 1. Register
Đăng ký thành công
![Register Success](./public/results/register.png)
![Register Success](./public/results/mongo.png)

Đăng ký không thành công (Username trùng)
![Register Fail](./public/results/register_fail.png)

## 2. Login
Đăng nhập thành công -> redirect `/profile`  
![Login Success](./public/results/login.png)

Đăng nhập không thành công (Sai username/password) -> redirect `/login`  
![Login Fail](./public/results/logout.png)

## 3. Profile
- Chưa login → redirect `/login`  
![No Session](./public/results/logout.png)

- Đã login → hiển thị `Welcome <username>`  
![Profile](./public/results/login.png)

## 4. Logout
Logout thành công -> redirect `/login`  
![Logout](./public/results/logout.png)