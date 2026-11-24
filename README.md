# WD-Lab03 — HTML & CSS Management Applications

Bài thực hành gồm hai ứng dụng giao diện quản lý tĩnh, sử dụng HTML5, CSS và tài nguyên cục bộ.

| Ứng dụng | Thư mục | Nội dung |
| --- | --- | --- |
| Cosmos Archive | [`cosmos-archive/`](cosmos-archive/) | Cá nhân hóa PhotoNest thành thư viện 12 hình minh họa thiên văn, 4 chủ đề, bộ lọc CSS, chi tiết và tải ảnh. |
| StudyTrack | [`studytrack/`](studytrack/) | Quản lý 9 nhiệm vụ học tập mẫu, 3 danh mục, tổng quan, chi tiết và biểu mẫu. |

## Cách chạy

Mở `cosmos-archive/index.html` hoặc `studytrack/index.html` bằng trình duyệt. Không cần cài thư viện hay kết nối Internet. Có thể phục vụ cùng thư mục qua máy chủ HTTP tĩnh cục bộ.

## Thao tác

- Cosmos Archive: chọn chủ đề, mở chi tiết ảnh, tải SVG và thử biểu mẫu ghi nhận thông tin.
- StudyTrack: chọn danh mục, mở chi tiết nhiệm vụ và thử biểu mẫu ghi nhận nhiệm vụ.
- Thử gửi biểu mẫu khi thiếu trường bắt buộc và khi nhập đủ dữ liệu. Trang xác nhận chỉ là HTML tĩnh; danh sách không thay đổi.

## Tài nguyên và giới hạn

Cosmos Archive phát triển từ mã nguồn mẫu PhotoNest do giảng viên cung cấp cho WD-Lab03. Các SVG thiên văn và logo StudyTrack được tạo riêng cho bài; hình thiên văn là minh họa, không phải ảnh quan sát. Dataset StudyTrack là dữ liệu mô phỏng.

Không sử dụng JavaScript, framework, backend hoặc cơ sở dữ liệu. Biểu mẫu GET không tải tệp lên hay lưu dữ liệu; không nhập thông tin nhạy cảm.
