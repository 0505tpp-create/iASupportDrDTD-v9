# iASupportDrDTD (v9)
Ứng dụng web/PWA hỗ trợ tính toán tham khảo:
1. Hạ Natri máu
2. Tăng Natri máu
3. Bù NaHCO₃ trong toan chuyển hóa nặng
4. Độ thanh thải Creatinin (Cockcroft-Gault, IBW Devine, ABW, BMI) — hỗ trợ nhập Creatinin máu theo **μmol/L** (mặc định) và **mg/dL**

## Chạy cục bộ
Mở `index.html` bằng trình duyệt. Để cài PWA/service worker, triển khai qua HTTPS (ví dụ GitHub Pages).

## Triển khai GitHub Pages
1. Tạo repository `iASupportDrDTD`.
2. Giải nén và upload toàn bộ nội dung thư mục này lên thư mục gốc của repository.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Mở URL GitHub Pages trên iPhone bằng Safari → Share → Add to Home Screen.

## Lưu trữ
Dữ liệu được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại. Dùng Xuất dữ liệu/Nhập dữ liệu để sao lưu hoặc chuyển thiết bị. Không có đồng bộ đám mây hoặc mã hóa dữ liệu y tế; không lưu dữ liệu định danh bệnh nhân thật trên thiết bị không được bảo vệ.

## Lưu ý lâm sàng
Công cụ dùng công thức và giả định được mô tả trong tài liệu nguồn của người dùng. Các kết quả không thay thế đánh giá lâm sàng, phác đồ hiện hành, theo dõi điện giải/khí máu hoặc y lệnh.
