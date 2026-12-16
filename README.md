# AN Coffee & Tea

Website chính thức và công cụ quản lý công thức, giá vốn, doanh thu và dòng tiền của AN Coffee & Tea.

## Triển khai GitHub Pages

1. Mở **Settings → Pages** trong repository.
2. Chọn **Deploy from a branch**.
3. Chọn nhánh `main`, thư mục `/ (root)`, rồi **Save**.
4. Chờ GitHub Pages hoàn tất build. Đường dẫn website sẽ được hiển thị ngay trong mục Pages.

## Công cụ quản lý

Ứng dụng chính được tải từ `assets/dashboard.html.gz.b64` qua `index.html`. Mở trình duyệt hiện đại có hỗ trợ Fetch, gzip stream decompression và JavaScript.

### Dữ liệu và sao lưu

- Công thức, giá nhập và dữ liệu chốt sổ được lưu trong `localStorage` của trình duyệt.
- Dữ liệu không tự đồng bộ giữa máy tính, điện thoại hoặc các trình duyệt khác nhau.
- Dùng chức năng **Sao lưu (.json)** định kỳ và cất file backup ở nơi an toàn.
- Dùng **Khôi phục (.json)** để nhập lại bản backup.

### Ghi chú công thức

Các định lượng và giá mặc định trong ứng dụng là dữ liệu cấu hình ban đầu, cần được đối chiếu với nguyên liệu, dụng cụ và quy trình thực tế của quán trước khi dùng làm định mức vận hành.
