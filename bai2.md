# BÀI 2 - VẬN DỤNG CƠ BẢN: BẢO MẬT API QUẢN LÝ HÀNG TỒN KHO

## Phần 1 - Phân tích logic

### Nguyên nhân lỗi

Trong `JwtAuthenticationFilter`, đoạn mã sau được sử dụng để xác thực JWT:

```java
if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null))
```

Tuy nhiên, theo cách triển khai chuẩn của `JwtTokenProvider`, phương thức:

```java
validateToken(String token, UserDetails userDetails)
```

cần nhận một đối tượng `UserDetails` để thực hiện các bước kiểm tra như:

```java
String username = extractUsername(token);

return username.equals(userDetails.getUsername())
        && !isTokenExpired(token);
```

Nhưng trong mã nguồn hiện tại:

```java
tokenProvider.validateToken(jwt, null)
```

tham số `userDetails` được truyền vào là `null`.

Điều này dẫn đến các vấn đề:

1. Không thể so sánh username trong JWT với username của người dùng.
2. Có thể phát sinh `NullPointerException` khi gọi:

```java
userDetails.getUsername()
```

3. Phương thức `validateToken()` sẽ trả về `false`.
4. Khối lệnh tải thông tin người dùng sẽ không được thực thi:

```java
UserDetails userDetails =
        userDetailsService.loadUserByUsername(username);
```

5. Authentication không được đưa vào `SecurityContextHolder`.
6. Spring Security xem request là chưa xác thực và trả về:

```text
403 Forbidden
```

---

### Điểm không nhất quán

Luồng xử lý hiện tại:

```text
validateToken(jwt, null)
      ↓
Không có UserDetails
      ↓
Xác thực thất bại
      ↓
Không load UserDetails
      ↓
Không tạo Authentication
      ↓
403 Forbidden
```

Trong khi luồng đúng phải là:

```text
Lấy username từ JWT
      ↓
Load UserDetails
      ↓
validateToken(jwt, userDetails)
      ↓
Tạo Authentication
      ↓
Đưa vào SecurityContextHolder
      ↓
Cho phép truy cập API
```

---

## Phần 2 - Mã nguồn đã sửa

### JwtAuthenticationFilter.java

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Autowired
    private JwtTokenProvider tokenProvider;

    @Autowired
    private UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain)
            throws ServletException, IOException {

        try {

            String jwt = getJwtFromRequest(request);

            if (StringUtils.hasText(jwt)) {

                // Bước 1: Lấy username từ JWT
                String username =
                        tokenProvider.getUsernameFromJWT(jwt);

                // Bước 2: Load UserDetails
                UserDetails userDetails =
                        userDetailsService.loadUserByUsername(username);

                // Bước 3: Validate token với UserDetails
                if (tokenProvider.validateToken(jwt, userDetails)) {

                    UsernamePasswordAuthenticationToken authentication =
                            new UsernamePasswordAuthenticationToken(
                                    userDetails,
                                    null,
                                    userDetails.getAuthorities());

                    authentication.setDetails(
                            new WebAuthenticationDetailsSource()
                                    .buildDetails(request));

                    // Bước 4: Đưa Authentication vào SecurityContext
                    SecurityContextHolder.getContext()
                            .setAuthentication(authentication);
                }
            }

        } catch (Exception ex) {
            logger.error(
                    "Could not set user authentication in security context",
                    ex);
        }

        filterChain.doFilter(request, response);
    }

    private String getJwtFromRequest(HttpServletRequest request) {

        String bearerToken =
                request.getHeader("Authorization");

        if (StringUtils.hasText(bearerToken)
                && bearerToken.startsWith("Bearer ")) {

            return bearerToken.substring(7);
        }

        return null;
    }
}
```

---

## Luồng xử lý sau khi sửa

```text
Client gửi JWT
        ↓
JwtAuthenticationFilter đọc Bearer Token
        ↓
Lấy username từ JWT
        ↓
Load UserDetails từ Database
        ↓
validateToken(jwt, userDetails)
        ↓
JWT hợp lệ
        ↓
Tạo UsernamePasswordAuthenticationToken
        ↓
Đưa vào SecurityContextHolder
        ↓
Spring Security nhận diện người dùng đã đăng nhập
        ↓
Cho phép truy cập API
```

---

## Kết quả mong đợi

Khi gửi request:

```http
GET /api/products
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

Hệ thống sẽ:

```text
JWT hợp lệ
User được xác thực
Authentication được lưu trong SecurityContext
API trả về dữ liệu thành công
```

Thay vì:

```text
403 Forbidden
```

---

## Kết luận

Lỗi xảy ra do `validateToken()` yêu cầu đối tượng `UserDetails` nhưng `JwtAuthenticationFilter` lại truyền `null`. Cách khắc phục là:

1. Trích xuất username từ JWT.
2. Tải UserDetails bằng UserDetailsService.
3. Gọi `validateToken(jwt, userDetails)`.
4. Tạo `Authentication`.
5. Đưa Authentication vào `SecurityContextHolder`.

Sau khi sửa, Spring Security sẽ nhận diện chính xác người dùng từ JWT và cho phép truy cập các API được bảo vệ.