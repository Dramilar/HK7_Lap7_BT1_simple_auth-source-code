# Demo Cookie Authentication với Express & MongoDB

Dự án này minh họa cách triển khai **Cookie-based Authentication** trong Node.js sử dụng Express và MongoDB.  

---

## 🚀 Cài đặt & chạy

Cài đặt thư viện cần thiết (đảm bảo có file `package.json`):  
```bash
npm install express mongoose cookie-parser
```

Khởi động MongoDB (local) trước, sau đó chạy ứng dụng:  
```bash
node server.js
```

Server sẽ chạy tại:  
```bash
http://localhost:3001
```

---

## 🔑 Thông tin đăng nhập demo

```env
USERNAME=admin
PASSWORD=12345
```

User mẫu được hardcode trong code:  
```json
{
  "id": "1",
  "username": "admin",
  "password": "12345",
  "rolename": "adsys"
}
```

---



---

## 🧪 Test với Postman

### 1. Đăng nhập
```http
POST http://localhost:3001/login
Content-Type: application/json

{
  "username": "admin",
  "password": "12345"
}
```
Kết quả: Response `"Logged in!"` và cookie `auth_cookie_token` được trả về (Postman lưu ở tab Cookies).  
![Login](public/results/login.png)  
![Cookie](public/results/cookie.png)  


### 2. Truy cập Profile
```http
GET http://localhost:3001/profile
```
- Nếu cookie hợp lệ: `Welcome user 1, your cookie is valid.`  
- Nếu cookie sai/hết hạn: `401 Invalid or expired cookie`  
![Profile](public/results/profile.png)  

### 3. Đăng xuất
```http
POST http://localhost:3001/logout
```
Kết quả: `"Logged out."`, cookie bị xóa khỏi DB và client.  
![Logout](public/results/logout.png)  

### 4. Kiểm tra lại Profile sau khi logout
```http
GET http://localhost:3001/profile
```
Kết quả: `401 No cookie found`  
![Profile Fail](public/results/profile-fail.png)  

---

## 📝 Lưu ý
- Cookie được set với thời gian sống mặc định 5 phút.  
- Sau khi hết hạn hoặc logout, token sẽ bị xóa khỏi MongoDB.  
- Đây là bản demo, thực tế cần quản lý user trong DB và mã hóa mật khẩu bằng **bcrypt** hoặc thư viện tương tự.  
