

## Phần 1: Phân tích logic

### 1.1 Lỗi xảy ra

Khi chạy chương trình `MovieTicketJwtExample`, hệ thống in ra thông báo:



Invalid JWT: JWT signature does not match locally computed signature.

### 1.2 Nguyên nhân

Tại dòng 74 trong mã nguồn gốc:

```java

Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Phương thức ‎⁠Keys.secretKeyFor()⁠ mỗi lần gọi sẽ tạo ra một Secret Key ngẫu nhiên hoàn toàn mới. Trong khi đó, JWT đã được ký bằng biến ‎⁠key⁠ ở dòng 51, nhưng lại bị giải mã bằng ‎⁠differentKey⁠ — một key hoàn toàn khác.

1.3 Liên hệ quy trình tạo và xác minh JWT

Quy trình JWT hoạt động theo nguyên tắc:

1. Tạo token (Sign): Server dùng Secret Key để ký vào token, tạo ra phần Signature.

2. Xác minh token (Verify): Server dùng cùng Secret Key đó để tính lại Signature và so sánh với Signature trong token.

Nếu key ký và key xác minh khác nhau → Signature không khớp → thư viện JJWT ném ra ‎⁠SignatureException⁠ → token bị coi là không hợp lệ.

Đây là nguyên tắc cốt lõi của thuật toán đối xứng HS256: key dùng để ký và key dùng để xác minh phải giống nhau.

Phần 2: Mã nguồn đã sửa

2.1 Điểm sửa đổi

Vị trí

Trước (lỗi)

Sau (đã sửa)

Dòng 74

Tạo ‎⁠differentKey⁠ mới để verify

Dùng cùng biến ‎⁠key⁠ để verify

Dòng 77-89

Parse token nhiều lần

Parse 1 lần, lấy ‎⁠Claims⁠ rồi trích xuất



2.2 Mã nguồn hoàn chỉnhimport io.jsonwebtoken.Claims;

import io.jsonwebtoken.Jwts;

import io.jsonwebtoken.SignatureAlgorithm;

import io.jsonwebtoken.security.Keys;

import java.security. Key;

import java.util.Date;

import java.util.HashMap;

import java.util.Map;

public class MovieTicketJwtExample {

    public static void main(String[] args) {

        // (1) Tạo ra Secret Key

        Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

        // (2) Định nghĩa claims

        Map<String, Object> claims = new HashMap<>();

        claims.put("userId", 123L);

        claims.put("roles", "USER");

        // (3) Thiết lập thời gian phát hành và hết hạn

        Date now = new Date();

        Date expiration = new Date(now.getTime() + 3600 * 1000); // 1 giờ

        // (4) Xây dựng và ký JWT

        String jwtToken = Jwts.builder()

                .setClaims(claims)

                .setSubject("user@movieticket.com")

                .setIssuedAt(now)

                .setExpiration(expiration)

                .signWith(key, SignatureAlgorithm.HS256)

                .compact();

        System.out.println("Generated JWT: " + jwtToken);

        // (5) Giải mã và xác minh JWT - dùng CÙNG key đã ký

        try {

            Claims body = Jwts.parserBuilder()

                    .setSigningKey(key)

                    .build()

                    .parseClaimsJws(jwtToken)

                    .getBody();

            System.out.println("JWT is valid and verified!");

            System.out.println("Subject: " + body.getSubject());

            System.out.println("User ID: " + body.get("userId"));

            System.out.println("Roles: " + body.get("roles"));

        } catch (Exception e) {

            System.err.println("Invalid JWT: " + e.getMessage());

        }

    }

}

2.3 Kết quả sau khi sửaGenerated JWT: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjEyMywicm9sZXMiOiJVU0VSIiwic3ViIjoidXNlckBtb3ZpZXRpY2tldC5jb20iLCJpYXQiOjE3MTc...

JWT is valid and verified!

Subject: user@movieticket.com

User ID: 123

Roles: USER

Copy toàn bộ nội dung trên vào file `.md` rồi nộp bài!

