<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud DNS Hosting cho HostBill"></p>

# Showcase: HiTechCloud DNS Hosting cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán và quản lý DNS Hosting của HiTechCloud ngay trong HostBill.

Tải về: [PowerPoint](hitechcloud-hostbill-dns-vi.pptx) · [PDF](hitechcloud-hostbill-dns-vi.pdf)

## Biến DNS quản lý thành sản phẩm xuất hoá đơn được

| Trước đây | Với dự án này |
| --- | --- |
| Gói DNS phải kích hoạt bằng tay sau mỗi lần khách trả tiền | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại Create chỉ trả hoá đơn còn mở |
| Khách phải nhờ hỗ trợ thêm từng bản ghi | Vùng DNS và bản ghi sửa ngay ở trang dịch vụ |

## Module HostBill làm được gì

<img src="images/features-vi.png" alt="Đặt đơn tự động; Vùng DNS; Bản ghi DNS; Gia hạn; Tạm ngưng rõ ràng; Thao tác được bảo vệ">

## Từ hoá đơn đã trả đến DNS dùng được

<img src="images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → DNS sẵn sàng">

## Các tệp và plugin cần có

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.hitechcloud_dns.php | Module Hosting: các hàm vòng đời và option sản phẩm |
| lib/DnsGroup.php | Thao tác và từ khoá nhận sản phẩm của nhóm này |
| user/ + templates/clientarea/ | Controller và giao diện của widget HiTechCloud ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron, nhật ký API |

## Cài lên HostBill

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén vào thư mục gốc HostBill, kích hoạt hitechcloud_dns
3. Thêm App connection rồi bấm Test connection
4. Nhập sản phẩm của nhóm này từ plugin lõi

```bash
unzip hitechcloud-hostbill-dns-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_dns
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Cần kiểm tra trước khi bán

- **Bắt buộc có plugin lõi.** Cài hitechcloud-hostbill-core trước: HostBill chạy PHP 8.1 đến 8.4
- **Terminate là yêu cầu huỷ.** Yêu cầu huỷ được gửi đi, cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu
- **Chưa có nút ở trang quản trị.** Thao tác nằm ở widget trang khách. Trang tài khoản phía quản trị mới chỉ hiện liên kết dịch vụ
- **API không có tạm ngưng.** Dịch vụ HiTechCloud vẫn chạy và vẫn tính tiền cho bạn, kể cả khi HostBill báo đã tạm ngưng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-dns-vi.pdf)
