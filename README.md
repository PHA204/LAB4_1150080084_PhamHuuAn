# LAB 4 --- Trao đổi khóa Diffie–Hellman và TCP Socket (Alice – Bob – DESCS – Socket CLI – Socket Swing – SQL Server)

## 1. Thông tin sinh viên

-   **Họ và tên:** Phạm Hữu Ân
-   **MSSV:** 1150080084
-   **Mã lớp:** CNPM1

------------------------------------------------------------------------

## 2. Mục tiêu

-   Hiểu giao thức trao đổi khóa Diffie–Hellman (DH): hai bên tự tính
    được cùng một khóa chung mà không gửi khóa đó qua mạng.
-   Bài 4.1: cài đặt `frm_Alice` và `frm_Bob` trao đổi khóa công khai
    qua tệp trong thư mục `data_lab4`, so sánh vân tay (fingerprint)
    SHA-256 của khóa chung, dẫn xuất khóa DES 8 byte và dùng
    `frm_DESCS` để Alice mã hóa, Bob giải mã.
-   Bài 4.2: cài đặt trao đổi khóa DH qua TCP Socket (cổng `12345`)
    giữa Server và Client, dẫn xuất khóa AES 16 byte và mã hóa mọi
    thông điệp bằng AES-GCM; chạy ở chế độ dòng lệnh và giao diện
    Swing.
-   Chạy Server ở luồng nền (`ServerWorker`) để giao diện không bị đứng
    hình.
-   Ghi nhật ký sự kiện (tác nhân, thao tác, kết quả) vào bảng
    `dbo.EventHistory` của Microsoft SQL Server, không lưu bản rõ, khóa
    riêng hay bí mật chung.

> **Lưu ý an toàn:** Khóa riêng và bí mật chung không bao giờ được ghi
> ra tệp; chỉ `A.pub`, `B.pub` (khóa công khai) và `A.txt`, `B.txt`
> (khóa DES dẫn xuất, chỉ để học) nằm trong `data_lab4`. Không đưa mật
> khẩu SQL vào repository hay ảnh minh chứng. DH thuần không xác thực,
> chỉ chạy trên máy/mạng thực hành của mình.

------------------------------------------------------------------------

## 3. Môi trường thực hành

### 3.1. Phần mềm

  Thành phần       Phiên bản / ghi chú
  ---------------- ---------------------------------------------------------------
  JDK              17 hoặc 21 (`maven.compiler.release = 17`)
  IDE              Apache NetBeans (project Maven `LAB4_DHSocket`)
  Thư viện         Chỉ `mssql-jdbc 12.8.1.jre11`; Diffie–Hellman, DES, AES và Socket dùng sẵn trong Java
  CSDL             SQL Server Express, instance `SQLEXPRESS`, TCP/IP cổng `14333`
  Công cụ CSDL     SQL Server Management Studio (SSMS)
  Package          `week_04`, lớp chính `week_04.frm_Menu`

### 3.2. Cơ sở dữ liệu

-   Database: `LAB4_DHSocket`.
-   Bảng: `dbo.EventHistory` (`id`, `event_time`, `actor`,
    `action_name`, `result_status`).
-   Tài khoản `lab4_user` chỉ có quyền `SELECT`, `INSERT` trên
    `dbo.EventHistory`.
-   Kết nối thử trong SSMS: Server `127.0.0.1,14333`, SQL Server
    Authentication, tích Trust server certificate.

### 3.3. Cấu trúc mã nguồn (package `week_04`)

  Nhóm            Tệp
  --------------- ----------------------------------------------------------
  Dùng chung      `CryptoUtil`, `LocalExchange`, `FileTextIO`
  Kết nối CSDL    `DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu`
  Bài 4.1         `frm_Alice`, `frm_Bob`, `frm_DESCS`
  Bài 4.2         `SocketProtocol`, `socket_Server`, `socket_Client`, `ServerWorker`
  Form bài 4.2    `frm_socket_Server`, `frm_socket_Client`
  Menu            `frm_Menu`

Script SQL: `01_Tao_CSDL.sql`, `02_Tao_User_SQL.sql`, `03_Kiem_Tra.sql`.

------------------------------------------------------------------------

## 4. Chuẩn bị project và SQL Server

1.  Tạo project Maven `LAB4_DHSocket` tại `C:\BaoMat`, Group Id
    `vn.edu.lab`, package `week_04`; xóa lớp `main` mặc định.
2.  Thay nội dung `pom.xml` theo tài liệu (chỉ khai báo `mssql-jdbc`),
    sau đó **Clean and Build** (`Shift+F11`) và xác nhận `BUILD SUCCESS`.
3.  Tạo ba lớp dùng chung `CryptoUtil`, `LocalExchange`, `FileTextIO`.
4.  Trong SSMS, chạy `01_Tao_CSDL.sql` rồi `02_Tao_User_SQL.sql`.
5.  Đăng nhập thử bằng `lab4_user` trong SSMS để xác nhận kết nối.
6.  Tạo `DbConfig`, `HistoryDao`, form `frm_KetNoiSQL`, `frm_LichSu`;
    chạy `Test Connection` trên form.

Mọi form (trừ `frm_Menu`) đặt `defaultCloseOperation = DISPOSE`, thêm
`import javax.swing.JOptionPane;` và `setLocationRelativeTo(null);` sau
`initComponents();`.

------------------------------------------------------------------------

## 5. Các bài thực hành

### 5.1. Cơ sở lý thuyết

-   Ví dụ tính tay: p = 23, g = 5, a = 6, b = 15 → A = 5⁶ mod 23 = 8,
    B = 5¹⁵ mod 23 = 19 → K = 19⁶ mod 23 = 2 = 8¹⁵ mod 23.
-   Trong chương trình p dài 2048 bit; bí mật chung dài 256 byte được
    băm SHA-256: khóa DES 8 byte (bài 4.1) và khóa AES 16 byte (bài
    4.2), mỗi loại có tiền tố riêng (`LAB4-DES`, `LAB4-AES`). Vân tay là
    16 ký tự HEX đầu của SHA-256(bí mật chung).
-   DH không xác thực: kẻ đứng giữa (MITM) có thể thay khóa công khai,
    nên hai bên so sánh vân tay qua kênh khác.

### 5.2. Bài 4.1 --- Alice, Bob và DESCS

  Bước   Alice                                           Bob
  ------ ----------------------------------------------- -----------------------------------------------------
  1      `Alice's Key Generate` → lưu `A.pub`            `Bob's Key Generate` → đọc `A.pub` (cùng p, g) → lưu `B.pub`
  2      `Bob's Key Display` (đọc `B.pub`)               `Alice's Key Display` (đọc `A.pub`)
  3      `Make Secret Key` → bí mật chung và vân tay     `Make Secret Key` → bí mật chung và vân tay
  4      `Encrypt Secret Key` → khóa DES, lưu `A.txt`    `Encrypt Secret Key` → khóa DES, lưu `B.txt`

-   Bob bấm Generate trước Alice → báo "Chưa có tệp ...A.pub" (đúng).
-   Kết quả đúng: hai vân tay giống nhau, hai khóa DES giống nhau;
    `data_lab4` có `A.pub`, `B.pub`, `A.txt`, `B.txt`.
-   `frm_DESCS` (DES-CBC, PKCS5, bản mã = Base64(IV 8 byte ‖ dữ liệu)):
    `Open Alice's Key` → `Encrypt` → xóa Plaintext → `Open Bob's Key` →
    `Decrypt` đúng; sửa 1 ký tự của Key → "Giải mã thất bại".

### 5.3. Bài 4.2 --- Diffie–Hellman với TCP Socket

-   Giao thức: Server (cổng 12345) chờ kết nối, gửi khóa công khai DH;
    Client tạo cặp khóa cùng p, g và gửi khóa công khai; hai bên tính
    khóa chung → khóa AES; mọi thông điệp mã hóa AES-GCM (bản mã =
    Base64(IV 12 byte ‖ dữ liệu ‖ tag 16 byte)).
-   **Dòng lệnh:** Run File `socket_Server.java`, rồi Run File
    `socket_Client.java`, gõ thông điệp (ví dụ `Hello Server`,
    `Xin chao Lab 4`), gõ `exit`. Vân tay khóa AES hai bên trùng nhau;
    Server in Ciphertext nhận được và Plaintext giải mã đúng.
-   **Giao diện:** Menu → `4.2 Socket Server` → `Start`; `4.2 Socket
    Client` → `Connect` → gửi thông điệp tiếng Việt có dấu; `Disconnect`
    rồi `Connect` lại (khóa AES mới, vân tay khác); `Stop` Server rồi
    `Connect` → báo "Không kết nối được (Server đã Start chưa?)".
-   **Hai máy (tùy chọn):** máy Server `ipconfig` lấy IPv4, cho phép
    Java qua Windows Firewall (mạng Private); máy Client nhập Server IP
    và Port 12345.

------------------------------------------------------------------------

## 6. Menu chính và kiểm tra SQL Server

1.  Tạo `frm_Menu` (title `LAB 4 - Diffie-Hellman và Socket`, giữ
    `EXIT_ON_CLOSE`) với các nút `4.1 Alice`, `4.1 Bob`, `4.1 DESCS`,
    `4.2 Socket Server`, `4.2 Socket Client`, `Kết nối SQL Server`,
    `Xem lịch sử`.
2.  `Run Project` (`F6`) → `Kết nối SQL Server` → `Test Connection`
    thành công.
3.  Làm lại 4.1 và 4.2 từ menu → `Xem lịch sử`: thấy các sự kiện
    `GENERATE_KEY`, `MAKE_SECRET`, `ENCRYPT`, `START`, `CONNECT`,
    `SEND`, `RECEIVE`...
4.  Trong SSMS chạy `03_Kiem_Tra.sql` để đối chiếu (20 sự kiện mới nhất
    và `TotalEvents`).

### Sự kiện ghi vào `dbo.EventHistory`

  Tác nhân        Thao tác
  --------------- --------------------------------------------------------------
  Alice, Bob      `GENERATE_KEY`, `READ_B.PUB` / `READ_A.PUB`, `MAKE_SECRET`, `SAVE_A.TXT` / `SAVE_B.TXT`
  DESCS           `ENCRYPT`, `DECRYPT`
  Server          `START`, `ACCEPT`, `RECEIVE`, `CLIENT_DISCONNECT`, `STOP`
  Client          `CONNECT`, `SEND`, `DISCONNECT`

### Kiểm thử bắt buộc

  Bài          Thao tác                                   Kết quả phải thấy
  ------------ ------------------------------------------ -----------------------------------------------
  4.1          Alice và Bob làm đủ 4 bước                 Hai vân tay và hai khóa DES trùng nhau
  4.1 DESCS    Alice mã hóa, Bob giải mã                  Bản rõ hiện lại đúng; sai 1 ký tự Key → thất bại
  4.2 CLI      Client gửi 2 thông điệp                    Vân tay AES trùng; Server giải mã đúng
  4.2 Swing    Gửi tiếng Việt, ngắt rồi kết nối lại       Nhận đúng; vân tay khác sau khi kết nối lại
  SQL Server   Làm lại 4.1 và 4.2                         Có các dòng sự kiện trong `dbo.EventHistory`

------------------------------------------------------------------------

## 7. Danh sách ảnh minh chứng

Lưu ảnh chụp trực tiếp từ máy thực hành vào `evidence/`:

``` text
evidence/
├── 01-sql-server-login-lab4-user.png
├── 02-maven-build-success.png
├── 03-frm-alice-after-4-steps.png
├── 04-frm-bob-matching-fingerprint.png
├── 05-bob-generate-before-alice-error.png
├── 06-data-lab4-files.png
├── 07-frm-descs-encrypt-decrypt.png
├── 08-frm-descs-wrong-key.png
├── 09-socket-cli-client-output.png
├── 10-socket-cli-server-output.png
├── 11-frm-socket-client.png
├── 12-frm-socket-server.png
├── 13-socket-reconnect-new-fingerprint.png
├── 14-frm-menu.png
├── 15-frm-lichsu.png
└── 16-ssms-kiem-tra.png
```

### Quy tắc bằng chứng

-   Chỉ dùng ảnh chụp từ máy thực hành thật làm bằng chứng.
-   Ảnh phải đọc được vân tay, thông báo, kết quả hoặc dữ liệu cần
    chứng minh.
-   Không dùng ảnh AI/mockup thay cho kết quả thực hành.
-   Không chụp mật khẩu SQL.
-   Nếu bước chưa hoàn thành, ghi `FAIL` hoặc `NOT COMPLETED` và mô tả
    lỗi.
-   Không ghi `PASS` nếu chưa có kết quả xác minh.
-   Không đưa mật khẩu hay token vào repository.

------------------------------------------------------------------------

## 8. Bảng kết quả PASS / FAIL

Điền trạng thái sau khi thực hiện và đối chiếu ảnh trong `evidence/`.

  Hạng mục                                                       Trạng thái      Evidence / ghi chú
  -------------------------------------------------------------- --------------- --------------------
  Project Maven build thành công (`BUILD SUCCESS`)               Chưa xác nhận   
  Đăng nhập SSMS bằng `lab4_user` thành công                     Chưa xác nhận   
  `Test Connection` trên `frm_KetNoiSQL` thành công              Chưa xác nhận   
  Bob Generate trước Alice báo lỗi thiếu `A.pub`                 Chưa xác nhận   
  Hai vân tay SHA-256 của Alice và Bob trùng nhau                Chưa xác nhận   
  Hai khóa DES của Alice và Bob trùng nhau                       Chưa xác nhận   
  `data_lab4` có `A.pub`, `B.pub`, `A.txt`, `B.txt`              Chưa xác nhận   
  `frm_DESCS`: Alice mã hóa, Bob giải mã đúng                    Chưa xác nhận   
  `frm_DESCS`: sai 1 ký tự Key bị từ chối                        Chưa xác nhận   
  Socket CLI: vân tay AES hai bên trùng nhau                     Chưa xác nhận   
  Socket CLI: Server giải mã đúng thông điệp của Client          Chưa xác nhận   
  Socket Swing: gửi/nhận tiếng Việt có dấu đúng                  Chưa xác nhận   
  Socket Swing: kết nối lại cho vân tay khóa AES mới             Chưa xác nhận   
  Socket Swing: Stop Server rồi Connect báo lỗi                  Chưa xác nhận   
  `frm_LichSu` hiện các sự kiện Alice/Bob/DESCS/Server/Client    Chưa xác nhận   
  `03_Kiem_Tra.sql` cho kết quả khớp `frm_LichSu`                Chưa xác nhận   

------------------------------------------------------------------------

## 9. Câu hỏi phân tích

Trả lời các câu hỏi sau trong báo cáo LAB 4:

1.  Mô tả các bước của Diffie–Hellman và chứng minh Alice và Bob tính
    ra cùng khóa K (dùng ví dụ p = 23, g = 5).
2.  Người nghe lén biết những giá trị nào và vì sao vẫn không tính được
    khóa chung? Nêu vai trò của bài toán logarit rời rạc.
3.  Vì sao Bob phải dùng cùng p, g với Alice? Điều gì xảy ra khi Bob
    Generate trước Alice?
4.  Vì sao hai vân tay khác nhau nếu Alice Generate lại sau khi Bob đã
    đọc khóa?
5.  Vì sao bí mật chung được băm SHA-256 trước khi dùng làm khóa DES
    hoặc AES? Vì sao dùng hai tiền tố khác nhau `LAB4-DES` và `LAB4-AES`?
6.  Khóa riêng không được ghi ra tệp có ý nghĩa gì? Những tệp nào nằm
    trong `data_lab4` và vì sao chỉ chúng được ghi?
7.  DH có xác thực được người gửi không? Mô tả tấn công kẻ đứng giữa và
    cách vân tay giúp phát hiện.
8.  Vì sao DES chỉ để minh họa? So sánh DES-CBC (bài 4.1) với AES-GCM
    (bài 4.2).
9.  Bản mã AES-GCM trong bài 4.2 gồm những phần nào? Tính độ dài bản mã
    của thông điệp `Hello Server` (12 byte).
10. Vì sao mỗi lần Client kết nối lại cho vân tay khóa AES khác?
11. Vì sao Server phải chạy ở luồng nền (`ServerWorker`) trên giao diện
    Swing? Điều gì xảy ra nếu gọi `accept()` trực tiếp trong nút Start?
12. Vì sao `dbo.EventHistory` không lưu bản rõ, khóa riêng hay bí mật
    chung, và `lab4_user` chỉ có quyền `SELECT`/`INSERT`?

Câu trả lời cần dựa trên kết quả thực hành và nội dung tài liệu LAB 4;
phân biệt rõ kết quả kỳ vọng với kết quả đã quan sát.

------------------------------------------------------------------------

## 10. Lỗi thường gặp

  Hiện tượng                                       Kiểm tra / xử lý
  ------------------------------------------------ -----------------------------------------------------------
  `cannot find symbol ... variable txt_key`        Tên biến trên form khác tên trong mã; dùng Change Variable Name.
  `cannot find symbol ... class JOptionPane`       Thiếu `import javax.swing.JOptionPane;`.
  `cannot find symbol ...` (lớp khác)              Chưa tạo lớp, sai tên tệp hoặc sai package.
  Bấm nút không có phản ứng                        Mã dán nhầm hàm của nút khác; nhấp đúp lại đúng nút ở tab Design.
  `Could not find or load main class ...frm_Menu`  Chưa tạo `frm_Menu`; dùng Run File (`Shift+F6`) cho từng form.
  Chữ tiếng Việt bị lỗi (`Ã¡...`)                  Tệp không lưu UTF-8; dùng đúng `pom.xml` (`sourceEncoding UTF-8`).
  `No suitable driver found for jdbc:sqlserver`    Thiếu `mssql-jdbc` trong `pom.xml`; Clean and Build lại.
  `Login failed for user`                          Sai mật khẩu hoặc chưa bật Mixed Mode + Restart dịch vụ.
  `TCP/IP connection ... port 14333 has failed`    Chưa bật TCP/IP, chưa đặt IPAll TCP Port 14333 hoặc chưa Restart.
  `INSERT/SELECT permission was denied`            Chưa cấp quyền; chạy lại script `02_Tao_User_SQL.sql`.
  `Chưa có tệp ...A.pub`                           Bob tạo khóa trước Alice; Alice Generate trước.
  Hai vân tay khác nhau                            Một bên Generate lại sau khi bên kia đã đọc; làm lại Generate → Display → Make Secret.
  `Address already in use: bind`                   Cổng 12345 đang dùng; Stop server cũ hoặc đổi Port.
  `Connection refused`                             Server chưa Start hoặc sai IP/cổng; kiểm tra Firewall.
  Giao diện đứng hình khi Start                    Gọi `accept()` trực tiếp trong nút; dùng `ServerWorker` (luồng nền).

------------------------------------------------------------------------

## 11. Kết luận

LAB 4 cài đặt trao đổi khóa Diffie–Hellman bằng Java theo hai cách: qua
tệp (Alice, Bob, DESCS) và qua TCP Socket (Server, Client). Hai bên tự
tính cùng một khóa chung mà không gửi khóa đó đi; khóa được dẫn xuất
bằng SHA-256 để mã hóa DES ở bài 4.1 và AES-GCM ở bài 4.2, mỗi lần kết
nối socket cho một khóa AES mới. DH thuần không xác thực nên cần so sánh
vân tay để phát hiện kẻ đứng giữa; nhật ký sự kiện trong SQL Server chỉ
lưu tác nhân, thao tác và kết quả.

Kết luận về mức độ hoàn thành phải căn cứ vào kết quả chạy thực tế, ảnh
trong `evidence/` và dữ liệu trong `dbo.EventHistory`. Không đánh dấu
hoàn thành nếu chưa có bằng chứng tương ứng.

------------------------------------------------------------------------

## 12. Tài liệu tham khảo

1.  Tài liệu hướng dẫn thực hành LAB 4 --- *Trao đổi khóa Diffie–Hellman
    và TCP Socket: Alice, Bob, DESCS, Socket CLI, Socket Swing, SQL
    Server*.
2.  Diffie, W. và Hellman, M. --- *New Directions in Cryptography*, IEEE
    Transactions on Information Theory (1976).
3.  RFC 7919 --- *Negotiated Finite Field Diffie-Hellman Ephemeral
    Parameters for TLS*.
4.  NIST SP 800-38D --- *Galois/Counter Mode (GCM)*.
5.  Oracle --- *Java Cryptography Architecture (JCA) Reference Guide* và
    *Java Networking: Sockets*.
6.  Microsoft --- *Microsoft JDBC Driver for SQL Server* và SQL Server
    Express documentation.

------------------------------------------------------------------------

**Trước khi nộp:** kiểm tra thông tin sinh viên; điền bảng PASS/FAIL; bổ
sung ảnh thật vào `evidence/` (không chụp mật khẩu); trả lời đủ 12 câu
hỏi. Tên file báo cáo: `CNPM1_LAB4_1150080084_PHAMHUUAN.docx`.
