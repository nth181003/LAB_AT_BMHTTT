# LAB 13 – Nhận diện và ứng phó các mối đe dọa đến an toàn thông tin

## 1. Thông tin sinh viên

* Họ và tên: Nguyễn Tấn Hưng

* MSSV: 1150080018

* Lớp: CNPM1

* Lab: LAB 13

## 2. Môi trường thực hành

* Nền tảng ảo hóa: VMware Workstation Pro (Network Adapter: Host-only)

* Máy ảo: Windows 11 25H2 x64

* Endpoint Protection: Microsoft Defender Antivirus (bật Real-Time & Tamper Protection)

* Công cụ dòng lệnh: Windows PowerShell 5.1

* Bộ công cụ Sysinternals: Sysmon (`Sysmon64.exe`), Autoruns (`Autoruns64.exe`), Process Explorer (`procexp64.exe`)

* Phân tích mạng & kịch bản: Wireshark + Npcap, Python 3.14

* Thư mục làm việc cục bộ: `C:\LAB3` (`Evidence`, `Tools`, `Downloads`, `Assets`)

## 3. Nội dung thực hành

### TH1 – Dựng môi trường và thu thập trạng thái Baseline

* Tạo máy ảo Windows 11 25H2 cô lập ở chế độ Host-only và tạo snapshot sạch ban đầu.

* Kiểm tra mã băm SHA-256 gói dữ liệu bài lab, cài đặt Python, Wireshark (Npcap) và bộ Sysinternals (Sysmon, Autoruns, Process Explorer).

* Ghi nhận trạng thái tham chiếu ban đầu (`baseline_os`, `baseline_defender`, `baseline_firewall`, `baseline_network`, `baseline_processes`).

### TH2 – Nhận diện tài sản, lỗ hổng, mối đe dọa và rủi ro

* Xây dựng bảng đánh giá rủi ro (Risk Register) gắn với các tài sản thực tế trên máy ảo.

* Phân loại năm nhóm nguồn đe dọa: hành động vô ý, hành động cố ý, thảm họa tự nhiên, lỗi kỹ thuật và lỗi quản lý.

### TH3 – Kiểm chứng quy trình phát hiện mã độc bằng EICAR

* Xác nhận trạng thái hoạt động của Microsoft Defender và tạo chuỗi kiểm thử tiêu chuẩn EICAR trong thư mục `Evidence`.

* Truy xuất nhật ký cảnh báo qua `Get-MpThreatDetection` và đối chiếu trên giao diện Windows Security (Protection history).

### TH4 – Kiểm thử xác thực tài khoản và phân tích nguy cơ keylogging

* Bật Audit Logon, tạo tài khoản thử nghiệm `lab3user` và thực hiện các phiên đăng nhập đúng/sai mật khẩu qua `runas`.

* Trích xuất và đối chiếu các sự kiện Security Log (`Event ID 4624`, `4625`, `4648`) trước và sau khi xoay vòng mật khẩu.

### TH5 – Phát hiện cơ chế duy trì quyền truy cập (Persistence) và cổng lắng nghe

* Cài đặt Sysmon theo cấu hình mẫu và xuất danh sách Autoruns ban đầu (`autoruns_before.csv`).

* Tạo mục tự khởi động thử nghiệm trong khóa `HKCU\...\Run` (`LAB3_Run_Demo`) và Scheduled Task (`LAB3_Persistence_Demo`), kiểm chứng sau khi đăng nhập lại bằng Autoruns và Sysmon.

* Chạy HTTP server cục bộ trên `127.0.0.1:8080`, dùng `Get-NetTCPConnection` và Process Explorer ánh xạ về tiến trình `python.exe`.

### TH6 – Quan sát lưu lượng mạng HTTP và HTTPS

* Sử dụng Wireshark bắt gói tin trên card Loopback khi gửi yêu cầu HTTP, quan sát nội dung chuỗi huấn luyện hiển thị nguyên văn trên Request URI.

* Bắt gói tin lưu lượng TLS/443 khi truy cập HTTPS để so sánh sự khác biệt giữa dữ liệu rõ và dữ liệu được mã hóa đường truyền.

### TH7 – Phân tích DoS, DDoS, Mail Bombing và Social Engineering

* Chạy kịch bản kiểm thử tải cục bộ giới hạn (`local_load_test.py`) nhắm vào `127.0.0.1:8080`.

* Thống kê địa chỉ nguồn phân tán từ `ddos_sample.csv` và phân tích tần suất/dung lượng thư rác từ `mailbomb_sample.csv`.

* Phân tích các dấu hiệu lừa đảo trong mẫu `phishing_email.txt` và phân loại sáu kỹ thuật Social Engineering từ `social_engineering_cases.csv`.

### TH8 – Dọn dẹp, phục hồi và băm SHA-256 toàn bộ bằng chứng

* Gỡ bỏ khóa Run, Scheduled Task, tài khoản `lab3user` và dừng tiến trình HTTP server cục bộ.

* Đối chiếu `autoruns_after.csv` với baseline ban đầu, xuất danh sách mã băm `evidence_sha256.csv` và khôi phục máy ảo về snapshot sạch.

## 4. Ảnh minh chứng

* `H1_VM_WindowsVersion.png`: Cấu hình máy ảo VMware Host-only và phiên bản Windows 11 (`winver`).

* `H2_ToolVersions.png`: Phiên bản Python, Wireshark, Sysmon, Autoruns và Process Explorer.

* `H3_Baseline_Defender_Firewall.png`: Trạng thái Baseline của Defender và Windows Firewall.

* `H4_ProtectionHistory_EICAR.png`: Cảnh báo phát hiện và cách ly tệp EICAR trong Protection history.

* `H5_Event4625.png`: Nhật ký sự kiện đăng nhập thất bại `Event ID 4625` của `lab3user` trên Event Viewer.

* `H6_Sysmon_Event1.png`: Ghi nhận sự kiện tạo tiến trình `Event ID 1` trên Sysmon/Operational.

* `H7_Autoruns_LAB3_Run_Demo.png`: Mục tự khởi động `LAB3_Run_Demo` hiển thị trên thẻ Logon của Autoruns.

* `H8_ProcessExplorer_Python.png`: Đối chiếu tiến trình `python.exe` lắng nghe cổng `8080` trên Process Explorer.

* `H9_HTTP_Plaintext.png`: Gói tin HTTP GET hiển thị rõ tham số truyền tải trên Wireshark.

* `H10_TLS_443.png`: Lưu lượng HTTPS/TLS được mã hóa trên Wireshark.

* `H10_Load_and_Log_Analysis.png`: Kết quả chạy tải cục bộ và thống kê log DDoS, Mail Bombing.

* `H10_Phishing_Offline.png`: Phân tích mẫu email phishing và bảng tình huống Social Engineering.

* `H11_Recovery_Verification.png`: Kết quả kiểm tra hệ thống sạch sau khi thực hiện dọn dẹp (Cleanup).

*(Ảnh minh chứng được bổ sung theo kết quả thực hành thực tế.)*

## 5. Báo cáo

* `Bao_cao_LAB13_Nguyen_Tan_Hung.docx`: Báo cáo thực hành Nhận diện và ứng phó các mối đe dọa an toàn thông tin.

## 6. Kênh Youtube

* https://www.youtube.com/@HungNguyen-zv9su
