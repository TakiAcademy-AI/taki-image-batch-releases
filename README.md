# TAKI IMAGE BATCH — bản cài đặt

Xử lý ảnh hàng loạt ngay trên máy: chọn thư mục ảnh, chỉnh kích thước, dung lượng, đóng logo và chữ, xem thử trên ảnh thật rồi xuất cả lô theo preset. Không cần tài khoản, ảnh không bị tải lên đâu cả.

![Bàn làm việc với lô ảnh mẫu](anh/S06-ban-lam-viec-day-du.png)

## ⬇️ Tải về

**[Tải bản mới nhất](https://github.com/TakiAcademy-AI/taki-image-batch-releases/releases/latest)**, rồi chọn tệp ở mục **Assets**:

| Máy | Tệp |
|---|---|
| Windows 10/11 (64-bit) | `TAKI-IMAGE-BATCH-Setup-<phiên bản>-x64.exe` |
| macOS, máy chip Apple (M1–M4) | `TAKI-IMAGE-BATCH-<phiên bản>-mac-arm64.dmg` |
| macOS, máy Intel | `TAKI-IMAGE-BATCH-<phiên bản>-mac-x64.dmg` |
| Linux (64-bit) | `TAKI-IMAGE-BATCH-<phiên bản>-linux-x86_64.AppImage` |

Không biết máy Mac dùng chip gì: menu Apple → **About This Mac**, dòng **Chip** ghi "Apple M…" thì tải bản arm64, ghi "Intel" thì tải bản x64.

## Làm được gì

- **Nhập ảnh:** chọn nhiều tệp, cả thư mục (kể cả thư mục con) hoặc kéo thả vào. Đọc JPG, PNG, WebP; tự nhận ra ảnh trùng.
- **Kích thước:** giữ nguyên, theo chiều rộng hoặc cao, cạnh dài tối đa, phần trăm, vừa khung (thêm nền) hoặc cắt đầy khung (kéo tay vùng cắt).
- **Dung lượng:** đặt chất lượng cố định hoặc giới hạn dung lượng tối đa cho mỗi ảnh.
- **Logo và chữ:** nhiều lớp logo, chữ tiếng Việt, dấu lặp chéo kiểu "BẢN DUYỆT"; chữ có thể tự điền tên gốc, mã SKU, số thứ tự.
- **Xem thử:** so trước và sau bằng thanh kéo, đặt song song, phóng to trên ảnh thật.
- **Nhiều bộ đầu ra:** một lần xuất ra nhiều bộ (website, gian hàng, mạng xã hội…), mỗi bộ có kích thước, định dạng và logo riêng.
- **Xuất an toàn:** kiểm tra trước khi chạy, không bao giờ ghi đè ảnh gốc, tạm dừng hoặc tiếp tục được, chạy lại riêng ảnh lỗi.
- **Preset và tự động hoá:** có sẵn 5 preset mẫu; chọn một thư mục theo dõi, ảnh mới bỏ vào là tự xử lý.

Trong ứng dụng có nút **Mở lô mẫu** để thử ngay với 12 ảnh sản phẩm.

## Ảnh chụp ứng dụng

| | |
|---|---|
| [![Nhập thư mục ảnh](anh/S03-nhap-thu-muc-anh.png)](anh/S03-nhap-thu-muc-anh.png) **Nhập thư mục ảnh** | [![So sánh trước và sau](anh/S20-so-sanh-truoc-va-sau.png)](anh/S20-so-sanh-truoc-va-sau.png) **So sánh trước và sau** |
| [![Đặt vị trí logo](anh/S22-dat-vi-tri-logo.png)](anh/S22-dat-vi-tri-logo.png) **Đặt vị trí logo** | [![Nhiều lớp logo, chữ và dấu lặp](anh/S24-nhieu-lop-va-dau-lap.png)](anh/S24-nhieu-lop-va-dau-lap.png) **Nhiều lớp logo, chữ và dấu lặp** |
| [![Kiểm tra trước khi xuất](anh/S31-kiem-tra-truoc-khi-xuat.png)](anh/S31-kiem-tra-truoc-khi-xuat.png) **Kiểm tra trước khi xuất** | [![Đang xử lý](anh/S36-dang-xu-ly.png)](anh/S36-dang-xu-ly.png) **Đang xử lý cả lô** |
| [![Hoàn tất](anh/S37-hoan-tat.png)](anh/S37-hoan-tat.png) **Hoàn tất, mở thư mục kết quả** | [![Theo dõi thư mục](anh/S45-thiet-lap-theo-doi-thu-muc.png)](anh/S45-thiet-lap-theo-doi-thu-muc.png) **Tự xử lý ảnh mới trong thư mục theo dõi** |

## Cài đặt trên Windows

1. Mở tệp `.exe` vừa tải.
2. Bộ cài chưa ký số nên Windows hiện "Windows protected your PC": bấm **More info** rồi **Run anyway**.
3. Làm theo các bước của trình cài.

## Cài đặt trên macOS

1. Mở tệp `.dmg` vừa tải, kéo **TAKI IMAGE BATCH** vào thư mục **Applications**.
2. Lần đầu mở: chuột phải vào ứng dụng trong Applications → **Open**, rồi bấm **Open** lần nữa. Bản cài chưa được Apple ký nên macOS hỏi xác nhận một lần.
3. Nếu macOS vẫn chặn: vào **System Settings → Privacy & Security**, kéo xuống, bấm **Open Anyway**.

## Cài đặt trên Linux

Cho phép chạy tệp AppImage (`chmod +x TAKI-IMAGE-BATCH-*.AppImage`) rồi mở nó.

## Riêng tư

Không đăng nhập, không gửi dữ liệu sử dụng, không gọi mạng khi chạy. Nhật ký và báo cáo không chứa nội dung ảnh.

## Kiểm tra tệp tải về

Mỗi bản phát hành kèm tệp `SHA256SUMS.txt`. Trên Windows, mở PowerShell ở thư mục chứa tệp vừa tải rồi chạy:

```powershell
Get-FileHash .\TAKI-IMAGE-BATCH-Setup-1.6.1-x64.exe -Algorithm SHA256
```

Trên macOS, Linux: `shasum -a 256 <tên tệp>`. Kết quả phải trùng với dòng tương ứng trong `SHA256SUMS.txt`.
