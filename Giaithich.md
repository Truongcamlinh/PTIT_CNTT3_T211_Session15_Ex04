Giải thích luồng

Khi người dùng đăng nhập, request đi qua Spring Security Filter Chain.

Sau đó AuthenticationManager nhận username và password người dùng nhập.

AuthenticationManager gọi CustomUserDetailsService.

CustomUserDetailsService gọi UserRepository để tìm user trong database.

Database trả về thông tin:

username
password đã hash
roles

Sau đó Spring Security dùng BCryptPasswordEncoder để kiểm tra:

passwordEncoder.matches(rawPassword, hashPasswordFromDatabase)

Nếu sai mật khẩu:

Đăng nhập thất bại

Nếu đúng mật khẩu:

Đăng nhập thành công

Sau khi đăng nhập thành công, Spring Security tạo đối tượng Authentication, lưu vào SecurityContext, rồi dùng roles để quyết định người dùng có được truy cập endpoint hay không.