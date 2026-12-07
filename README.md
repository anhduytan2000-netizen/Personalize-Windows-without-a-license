====================================================================

       CÔNG CỤ CÁ NHÂN HÓA & TỐI ƯU WINDOWS (IRM | IEX)

====================================================================



1. HƯỚNG DẪN MỞ POWERSHELL & NHẬP LỆNH IRM | IEX

--------------------------------------------------------------------

Bước 1: Mở PowerShell với quyền Quản trị viên (Administrator)

        Bạn có thể chọn 1 trong 2 cách sau:

        - Cách 1 (Nhanh nhất): Nhấn tổ hợp phím Windows + X trên bàn 

          phím, sau đó bấm chọn "Terminal (Admin)" hoặc 

          "Windows PowerShell (Admin)".

        - Cách 2 (Qua tìm kiếm): Bấm phím Windows (hoặc biểu tượng 

          Start), gõ chữ "PowerShell", nhìn sang bên phải chọn 

          "Run as administrator" (Chạy với quyền quản trị).

        * Lưu ý: Nếu có bảng thông báo User Account Control hiện lên, 

          hãy bấm "Yes" để đồng ý.



Bước 2: Nhập lệnh irm | iex để chạy công cụ

        Tại cửa sổ màu xanh (hoặc đen) của PowerShell, bạn sao chép 

        (Copy) toàn bộ dòng lệnh dưới đây, dán (Paste - bằng cách bấm 

        chuột phải hoặc Ctrl + V) vào màn hình rồi nhấn phím Enter:



irm "https://raw.githubusercontent.com/anhduytan2000-netizen/Personalize-Windows-without-a-license/main/code" | iex



        (Ghi chú: Hãy thay <TEN-USER> và <TEN-REPO> bằng tên tài khoản 

        và tên kho lưu trữ GitHub thực tế của bạn).



Bước 3: Chọn tính năng muốn sử dụng

        Chờ vài giây để bảng Menu hiện ra. Nhập số (1-9) hoặc chữ cái 

        (A, R) tương ứng với tính năng bạn cần rồi nhấn Enter.





2. DANH SÁCH TÍNH NĂNG

--------------------------------------------------------------------

[1] Chuyển đổi Giao diện Sáng / Tối (Dark / Light Mode)

    -> Đổi nhanh giao diện toàn bộ ứng dụng và thanh tác vụ Windows.



[2] Bật / Tắt Hiệu ứng Trong suốt (Transparency)

    -> Bật hoặc tắt hiệu ứng làm mờ kính để làm đẹp hoặc giảm tải GPU.



[3] Đổi Chuột phải Windows 11 về kiểu Cổ điển (Win 10)

    -> Hiện đầy đủ menu chuột phải ngay lập tức, bỏ qua "Show more options".



[4] Hiển thị Đuôi file (File Extensions) & File ẩn

    -> Giúp dễ dàng nhận biết định dạng tệp (.exe, .bat, .ps1...) và 

       truy cập các thư mục hệ thống bị ẩn.



[5] Hiện icon 'This PC' (My Computer) ra Desktop

    -> Đưa biểu tượng quản lý ổ đĩa ra ngoài màn hình chính.



[6] Tắt Telemetry & Theo dõi ngầm

    -> Vô hiệu hóa dịch vụ thu thập dữ liệu DiagTrack, tăng bảo mật 

       và tiết kiệm bộ nhớ RAM.



[7] Bật chế độ Ultimate Performance (Hiệu năng tối đa)

    -> Kích hoạt gói năng lượng ẩn giúp CPU hoạt động ở mức tối đa.



[8] Tắt Hiệu ứng hoạt ảnh thừa

    -> Chuyển sang chế độ Best Performance giúp đóng/mở cửa sổ tức thì.



[9] Tắt Search Highlights & Bing trong Start Menu

    -> Loại bỏ kết quả tìm kiếm mạng, giúp tìm ứng dụng trong máy 

       nhanh và gọn gàng hơn.



[A] Chạy TẤT CẢ các tối ưu khuyên dùng

    -> Tự động thực hiện hàng loạt các mục: 2, 3, 4, 5, 6, 9 và làm 

       mới lại Explorer.



[R] Khởi động lại Explorer (Restart Explorer)

    -> Áp dụng ngay các thay đổi về giao diện mà không cần khởi động 

       lại máy tính.



[0] Thoát chương trình.





3. LƯU Ý QUAN TRỌNG

--------------------------------------------------------------------

- Bắt buộc chạy quyền Admin: Nếu mở PowerShell thường (không có chữ 

  Administrator trên thanh tiêu đề), lệnh irm | iex sẽ báo lỗi đỏ do 

  không đủ quyền chỉnh sửa hệ thống.



- Lỗi kết nối mạng: Lệnh irm | iex cần có kết nối Internet để tải mã 

  nguồn trực tiếp từ GitHub về bộ nhớ tạm (RAM).



- Sao lưu trước khi dùng: Nên tạo một điểm khôi phục hệ thống (System 

  Restore Point) trước khi chạy các lệnh tinh chỉnh sâu.



- Khôi phục mặc định: Các tính năng dạng công tắc (số 1, 2, 3) có thể 

  trả về mặc định bằng cách chạy lại lệnh irm | iex và chọn lại phím 

  đó thêm một lần nữa.



- An toàn dữ liệu: Công cụ chạy trực tiếp trên RAM, không tải file cài 

  đặt hay để lại file rác trên ổ cứng của bạn.

====================================================================
