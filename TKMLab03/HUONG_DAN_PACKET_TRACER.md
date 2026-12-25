# Dựng file Packet Tracer ND-Lab03

Cisco Packet Tracer không tạo được file `.pkt` bằng CLI. Làm các bước sau rồi lưu `22110179_NguyenMinhQuy_ND-Lab03.pkt`.

1. Options → Preferences → Always Show Port Labels.
2. Kéo thiết bị: 2 × 2911 (R1, R2), 1 × 3560-24PS (MLS1), 2 × 2960-24TT (SW-A, SW-B), 8 × PC-PT. Đổi Display Name đúng tên.
3. Đấu cáp theo `configs/Cabling.txt` (Cross-Over: MLS1–SW-A và hai WAN R1–R2).
4. CLI từng thiết bị: Enable → dán file `configs/MLS1.txt`, `SW-A.txt`, `SW-B.txt`, `R1.txt`, `R2.txt` (bỏ qua dòng `copy running-config startup-config` nếu PT hỏi xác nhận: gõ `startup-config`).
5. Mỗi PC: Desktop → IP Configuration → Static theo `configs/PCs.txt`.
6. Chạy T01–T16 trong báo cáo. Failover: R1 `interface g0/1` → `shutdown` / `no shutdown`.
7. File → Save As đúng tên nộp. Copy running-config startup-config trên mọi thiết bị mạng.
