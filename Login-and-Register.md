# Login and Register 

## Register
### UI:
![Register](https://user-images.githubusercontent.com/34368022/85190001-3f238e00-b2de-11ea-9fae-e94b8cacb162.png)
### Spec:
- **Đăng ký với Google**: 
  - Nếu trước đó người dùng **đã đăng ký** với google: Xác thực và điều hướng tới trang chủ.
  - Nếu trước đó người dùng **chưa đăng ký** hiển thị pop-up đăng ký với google. 
    - Nếu người dùng nhấn cancel thì không làm gì hết 
    - Nếu người dùng xác thực thành công thì đăng ký cho người dùng và điều hướng tới trang chủ.
    - Nếu có lỗi xảy ra thông báo cho người dùng biết.
- **Trường Email**: Hiện thị bàn phím định dạng email với trường hợp người dùng sử dụng trên điện thoại
- **Trường Mật khẩu**: 
  - Hiển thị các ký tự ***** thay cho các ký tự
  - Mật khẩu có độ dài từ 6 - 255 ký tự.
- **Trường Nhập lại mật khẩu**: 
  - Hiển thị các ký tự ***** thay cho các ký tự
- **Tạo tài khoản**: 
  - Validate dữ liệu:
     - Người dùng không nhập email.
     - Người dùng không nhập không đúng định dạng email.
     - Mật khẩu có độ dài từ 6 - 255. 
     - Mật khẩu xác thực phải trùng khớp với mật khẩu đã nhập.
  - Validate thành công, đăng ký cho người dùng:
     - Tài khoản đã tồn tại, thông báo cho người dùng.
     - Lỗi server trả về thì hiển thị cho người dùng.
  - Đăng ký thành công thì điều hướng tới trang chủ.
 
- **Đăng nhập**: Điều hướng tới trang đăng nhập.
- **Lưu ý**: Khi người dùng nhập email, mật khẩu,... sau đó nhấn enter, thì tự động chuyển xuống trường tiếp theo. khi đã là trường cuối cùng nhấn enter thì đăng ký.

## Login:
### UI:
![Login](https://user-images.githubusercontent.com/34368022/85190005-48145f80-b2de-11ea-9929-2d2974c3c577.png)
### Spec:
- **Đăng ký với Google**: 
  - Nếu trước đó người dùng **đã đăng ký** với google: Xác thực và điều hướng tới trang chủ.
  - Nếu trước đó người dùng **chưa đăng ký** hiển thị pop-up đăng ký với google. 
    - Nếu người dùng nhấn cancel thì không làm gì hết 
    - Nếu người dùng xác thực thành công thì đăng ký cho người dùng và điều hướng tới trang chủ.
    - Nếu có lỗi xảy ra thông báo cho người dùng biết.
- **Trường Email**: Hiện thị bàn phím định dạng email với trường hợp người dùng sử dụng trên điện thoại
- **Trường Mật khẩu**: 
  - Hiển thị các ký tự ***** thay cho các ký tự
  - Mật khẩu có độ dài từ 6 - 255 ký tự.
- **Tạo tài khoản**: 
  - Validate dữ liệu:
     - Người dùng không nhập email.
     - Người dùng không nhập không đúng định dạng email.
     - Mật khẩu có độ dài từ 6 - 255.
  - Validate thành công, đăng nhập cho người dùng:
     - Đăng nhập lỗi, hiển thị cho người dùng.
  - Đăng nhập thành công thì điều hướng tới trang chủ.
 
- **Đăng ký**: Điều hướng tới trang đăng ký.
- **Lưu ý**: Khi người dùng nhập email, mật khẩu,... sau đó nhấn enter, thì tự động chuyển xuống trường tiếp theo. khi đã là trường cuối cùng nhấn enter thì đăng nhập.