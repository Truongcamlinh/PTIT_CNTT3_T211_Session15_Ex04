1. Vai trò của UserDetailsService

UserDetailsService là thành phần dùng để lấy thông tin người dùng từ database khi người dùng đăng nhập.

Khi nhập:

username: an
password: 123456

Spring Security sẽ gọi:

loadUserByUsername(username)

Nhiệm vụ của hàm này là:

Tìm user trong database theo username
↓
Lấy password đã mã hóa
↓
Lấy danh sách roles
↓
Trả về UserDetails cho Spring Security kiểm tra

Ví dụ:

@Override
public UserDetails loadUserByUsername(String username)
        throws UsernameNotFoundException {

    UserEntity user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));

    return org.springframework.security.core.userdetails.User.builder()
            .username(user.getUsername())
            .password(user.getPassword())
            .roles(user.getRoles().toArray(new String[0]))
            .build();
}
2. Vai trò của PasswordEncoder

PasswordEncoder dùng để:

Mã hóa mật khẩu khi đăng ký.
So sánh mật khẩu khi đăng nhập.

Khi đăng ký:

String hashPassword = passwordEncoder.encode(rawPassword);

Khi đăng nhập, Spring Security không giải mã mật khẩu. Nó dùng:

passwordEncoder.matches(rawPassword, encodedPassword);

Ví dụ:

Người dùng nhập: 123456
Database lưu: $2a$10$Yd...
Spring Security dùng matches() để so sánh
3. Vì sao không được lưu mật khẩu plain text?

Plain text là lưu mật khẩu dạng gốc:

username: an
password: 123456

Cách này cực kỳ nguy hiểm vì nếu database bị lộ, hacker sẽ thấy ngay mật khẩu thật của người dùng.

Hậu quả:

Chiếm tài khoản người dùng.
Dùng mật khẩu đó thử đăng nhập ở Facebook, Gmail, ngân hàng…
Làm mất uy tín hệ thống.
Không thể bảo vệ người dùng khi database bị rò rỉ.

Ngay cả khi database có firewall, VPN, phân quyền mạnh, vẫn có nguy cơ:

Nhân viên nội bộ xem dữ liệu.
SQL Injection.
Backup database bị lộ.
Server bị chiếm quyền.
Log/debug vô tình in ra mật khẩu.
4. Vì sao NoOpPasswordEncoder nguy hiểm?

NoOpPasswordEncoder nghĩa là không mã hóa mật khẩu.

Ví dụ:

.password("{noop}123456")

hoặc:

NoOpPasswordEncoder.getInstance()

Nó chỉ dùng cho demo cực kỳ đơn giản, không dùng cho hệ thống thật.

Về bản chất, nó tương đương với lưu mật khẩu plain text.

5. Vì sao nên dùng BCryptPasswordEncoder?

BCryptPasswordEncoder được khuyến nghị vì:

Không lưu mật khẩu gốc.
Tự sinh salt cho từng mật khẩu.
Cùng một mật khẩu nhưng mỗi lần mã hóa ra chuỗi khác nhau.
Có cơ chế làm chậm quá trình dò mật khẩu brute-force.
Phù hợp cho hệ thống web hiện đại.

Ví dụ:

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

Khi mã hóa:

passwordEncoder.encode("123456");

có thể ra:

$2a$10$8sHd9F...