# Giang Sơn — website giới thiệu game

Website: https://phanlongvnn.github.io/giang-son-website/

Game indie quản lý võ phủ, chiến thuật đội hình và giao đấu 5v5, mang cảm hứng Đại Việt. Bản website gồm trailer, cốt truyện, 16 class với kỹ năng/diễn hoạt và tin phát triển.

## Cập nhật

Website tĩnh, GitHub Pages triển khai từ nhánh `main`, thư mục gốc. Đổi nội dung trong `content.json`, giữ tài nguyên ảnh/video ở `assets/`, rồi commit và push. `characters.json` lưu phần giới thiệu 16 class. Không có khóa API hay backend quản lý trên hosting.

Trang `quan-ly.html` chỉ đọc trên GitHub Pages; công cụ viết bài/upload có trong bản tác giả cục bộ riêng. Sau khi sửa bằng công cụ cục bộ, đồng bộ bản static sang repo này để phát hành.

Ảnh giao diện là mockup mỹ thuật, diễn hoạt class dùng sprite gốc chưa ghép VFX/đối thủ. Demo game tập trung trong nước, 5v5; chưa phải thông báo ra mắt. Font Noto Serif kèm giấy phép OFL trong assets. Hình/nhạc trailer giữ nguồn và giới hạn quyền thương mại như dự án gốc; không tự nhận đây là nhạc miễn phí bản quyền.


## Thiết kế sảnh võ phủ v3

Mở đầu bằng tranh cổng làng, logo/nút theo UI game; trailer ngay sau đó. Khu16class có hai cánh8người, nhân vật lớn/kỹ năng/diễn hoạt ở giữa, chỉ bấm hoặcEnter để xem, không tooltip. Cốttruyện3chặng; lời ngỏ và chuyện chạyGrab/dùngAI giữ đúng thôngtin chủdựán.

Nền hero-v3.webp là bản imagegen chỉnh sạch từ tranh loading gốc, không phải ảnh gameplay. Logo/nhânvật/kỹnăng vẫn dùng tài nguyên đãcó. Bố cục chính ởportal.css; công cụquảnlýcục bộ khôngđổi.
