# Demo Basic Authentication với Express

Dự án này minh họa cách triển khai **Basic Authentication** trong Node.js sử dụng framework Express.  

---

## 🚀 Cài đặt & chạy

Cài đặt thư viện cần thiết (đảm bảo có file `package.json`):  
```bash
npm install
```

Chạy ứng dụng:  
```bash
node basic_auth.js
```

Server sẽ khởi chạy tại:  
```bash
http://localhost:3000
```

---

## 🔑 Thông tin đăng nhập mặc định

```env
USERNAME=admin
PASSWORD=12345
```

Cơ chế xác thực dùng HTTP header:  
```http
Authorization: Basic base64(username:password)
```

Trong Postman: chọn tab **Authorization → Basic Auth**, nhập username/password, Postman sẽ tự sinh header này.  

---



## 🧪 Test với Postman

1. **Truy cập `/` (không cần đăng nhập)**  

2. **Truy cập `/secure` không gửi Authorization header**  
   → Kết quả:  
   ```http
   401 Authentication required.
   ```  

3. **Truy cập `/secure` với sai username/password**  
   → Kết quả:  
   ```http
   403 Access denied.
   ```  
   ![Wrong Auth](public/results/secure_denied.png)  

4. **Truy cập `/secure` với đúng username/password**  
   → Kết quả:  
   ```http
   You have accessed a protected resource 🎉
   ```  
   ![Correct Auth](public/results/secure.png)  

4. **Truy cập `/public` 
   ![Public](public/results/public.png)  

---


  ```
