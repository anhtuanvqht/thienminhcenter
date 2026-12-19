# Thiện Minh Center — Website giới thiệu

Landing page một trang cho **Thiện Minh Center – Hệ thống thẩm mỹ công nghệ cao Đà Nẵng**.

- Địa chỉ: 89 Lê Đình Lý, Q. Thanh Khê, TP. Đà Nẵng
- Hotline: 0911 110 562 – 0345 645 793
- Fanpage: https://www.facebook.com/Godivakoreadanang

## Nội dung trang

Hero slider · thanh ưu đãi · giới thiệu · 8 dịch vụ · lý do chọn · cơ sở vật chất · kết quả khách hàng · tin tức · form đặt lịch.

## Kỹ thuật

- HTML/CSS/JS thuần, không build, không phụ thuộc thư viện ngoài.
- Ảnh có 2 kích thước: `img/sm/` (760px, cho điện thoại) và `img/` (1400px), chọn qua `srcset`.
- Tối ưu mobile: menu cuộn ngang, lưới 2 cột, thanh hành động cố định đáy màn hình, ô nhập 16px chống iOS tự zoom.

## Chạy thử

Mở `index.html` bằng trình duyệt, hoặc:

```bash
python3 -m http.server 8000
```

## Việc còn lại

- [ ] Form đặt lịch mới chỉ validate phía client, chưa gửi dữ liệu đi đâu — cần nối Google Sheet / CRM / webhook.
- [ ] Xác nhận lại giờ mở cửa (fanpage ghi "Always open").
- [ ] Cân nhắc thay ảnh thẻ dịch vụ bằng ảnh thực tế (ảnh hiện tại là poster có sẵn chữ, ở mobile chữ nhỏ khó đọc).
