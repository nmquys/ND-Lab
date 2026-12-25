# Hướng dẫn đưa ND-Lab02 lên GitHub

## 1. Chuẩn bị

- Cài Git và kiểm tra trong Terminal:

```bash
git --version
```

- Mở Terminal tại thư mục dự án `TKMLab02`.
- Vì báo cáo có họ tên và MSSV, nên tạo repository ở chế độ **Private** nếu không được yêu cầu công khai.
- Chỉ đưa file cần nộp lên GitHub. Không thêm file sao lưu `.bak`, mật khẩu, token hoặc thông tin đăng nhập.

## 2. Tạo repository trên GitHub

1. Đăng nhập tại [github.com](https://github.com) và chọn **New repository**.
2. Đặt tên, ví dụ `ND-Lab02-OSPF`.
3. Chọn **Private** hoặc **Public** theo yêu cầu của giảng viên.
4. Để trống các lựa chọn khởi tạo README, `.gitignore` và license, sau đó chọn **Create repository**.
5. Sao chép URL HTTPS của repository, dạng `https://github.com/<username>/<repository>.git`.

## 3. Khởi tạo và đẩy dự án

Trong Terminal, chạy tại thư mục `TKMLab02`:

```bash
git init -b main
git status --short
git add README.md NDLab02_Configs.txt HUONG_DAN_UPLOAD_GITHUB.md
```

Nếu đã có file Packet Tracer `.pkt` hoặc muốn đưa báo cáo cuối cùng lên, thêm đúng file đó. Không thêm bản sao lưu:

```bash
git add <ten-file>.pkt
```

Kiểm tra danh sách sẽ đưa lên trước khi commit:

```bash
git diff --cached --stat
git diff --cached --check
git status --short
```

Nếu Git chưa có tên và email, cấu hình thông tin của bạn rồi tạo commit:

```bash
git config user.name "Nguyen Minh Quy"
git config user.email "<email-dang-ky-GitHub>"
git commit -m "Add ND-Lab02 OSPF project"
```

Thay `<email-dang-ky-GitHub>` bằng email của bạn. Sau đó liên kết repository vừa tạo và đẩy nhánh `main`:

```bash
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

Thay `<username>` và `<repository>` bằng thông tin repository của bạn. Khi được hỏi xác thực, dùng trang đăng nhập hoặc quy trình xác thực GitHub; không ghi token vào lệnh hay file dự án.

## 4. Các lần cập nhật sau

```bash
git status
git add <ten-file-da-cap-nhat>
git diff --cached --stat
git commit -m "Update ND-Lab02 project"
git push
```

Sau khi lệnh `git push` thành công, mở trang repository trên GitHub và kiểm tra các file đã xuất hiện. GitHub không nhận file đơn lẻ lớn hơn 100 MB; nếu file Packet Tracer vượt giới hạn này, cần dùng Git LFS.