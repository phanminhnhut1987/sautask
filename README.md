# Sầu Task v1.6.0 – Windows Portable & Android APK

> **Dùng ngay — KHÔNG cần cài đặt trên Windows!**
> Giải nén và mở **`sautask.exe`** (Windows 10/11 64-bit), hoặc cài trực tiếp **`SauTask-v1.6.0-Android.apk`** (Android `arm64-v8a`).

## Giao diện ứng dụng

### Windows Desktop
![Giao diện Sầu Task Windows](./docs/screenshot.png)

### Android Mobile
<img src="./docs/screenshot-android.jpg" alt="Giao diện Sầu Task Android" width="320" />

---

## Tải về & Kiểm tra toàn vẹn (`SHA-256`)

- **Tải trọn bộ phát hành (.zip):** [Tải Sầu Task v1.6.0 (.zip)](https://github.com/phanminhnhut1987/sautask/archive/refs/heads/main.zip)
- Hoặc bấm nút xanh **`<> Code` → `Download ZIP`** ở góc trên phải của trang này.

| Nền tảng | Tệp | Dung lượng | SHA-256 |
| --- | --- | --- | --- |
| **Windows 64-bit (Portable)** | `sautask.exe` · `SHA256.txt` | `13,298,688 bytes` | `FCE8BE7E2E3F14C13DE72766044EF9B294F8B7DC049BCA8830AC94FC6D28F3B4` |
| **Android (`arm64-v8a`)** | `SauTask-v1.6.0-Android.apk` · `SauTask-v1.6.0-Android-SHA256.txt` | `16,323,093 bytes` | `CBC7529064A349F62E74E0BB1D6DA0A53EED7D45DE9D18BAFB785956E455320A` |

Kiểm tra `SHA-256` trên PowerShell:
```powershell
Get-FileHash .\sautask.exe -Algorithm SHA256
Get-FileHash .\SauTask-v1.6.0-Android.apk -Algorithm SHA256
```

*(Lần đầu mở `sautask.exe` trên Windows, nếu SmartScreen hiện cảnh báo "Windows protected your PC", bấm **More info → Run anyway**.)*

---

## Tính năng chính

- **Hôm nay (Tổng quan)**: 4 thẻ thống kê, biểu đồ `%` hoàn thành, thanh tiến độ theo 4 nhóm (*Cá nhân*, *Công ty*, *Học tập*, *Khác*), ghi nhớ trong ngày và danh sách *Cần làm ngay* / *Sắp tới 7 ngày*. Bấm trực tiếp vào từng công việc để mở đúng thẻ.
- **Quản lý công việc (CRUD) & Tìm kiếm trên Header**: Điều hướng 5 mục thống nhất trên Windows & Android (**`Hôm nay · Công việc · Theo dõi · Lịch · Cài đặt`**). Bấm nút kính lúp **`🔍`** trên thanh tiêu đề để tìm kiếm tức thì (hỗ trợ tiếng Việt không dấu). Từng công việc hiển thị thành thẻ bo tròn độc lập gọn gàng.
- **Kéo thả thay đổi vị trí mọi danh sách (Windows & Android)**: Hỗ trợ kéo thả mượt qua tay nắm **`⋮⋮`** bằng chuột hoặc cảm ứng (và phím mũi tên `↑`/`↓`/`←`/`→` trên Desktop) cho **Công việc** (trong từng nhóm hoặc chế độ **`Thứ tự tùy chỉnh`**), **Hôm nay**, **Lịch ghi nhớ** (*Tất cả ghi nhớ*), và **Sổ theo dõi** (cả 4 tab, hỗ trợ lưới 2 cột trên Windows). Mọi thẻ đều căn thẳng hàng cùng tay nắm **`⋮⋮`** (tự làm mờ và khóa kéo khi nhóm chỉ có 1 mục để đồng nhất giao diện); không xung đột cuộn dọc hay vuốt ngang hoàn thành/xóa trên Android; tự lưu & đồng bộ `sortOrder` qua Google Drive.
- **Sổ theo dõi (4 chế độ tổng quát)**:
  - **Trừ dần / Số kỳ**: Theo dõi số kỳ/lượt đã dùng, còn lại và giá trị còn lại; bấm **`- 1`** có popup xác nhận kèm `Hoàn tác`.
  - **Chu kỳ định kỳ**: Tính hạn tiếp theo từ ngày thực hiện gần nhất, tùy chọn **`Tự gia hạn khi qua mốc`** (bật mặc định) và tự đẩy nhắc việc vào `Công việc`.
  - **Chỉ số & Nhật ký**: Ghi nhận số đo theo từng mốc thời gian, tự hiển thị rõ **`Mới nhất`** và **`So với lần trước`**.
  - **Dòng tiền / Lãi & Gốc**: Nhập tối giản 5 trường (tiền gốc, lãi suất, ngày bắt đầu, kỳ hạn, chu kỳ nhận lãi), tính chính xác từng kỳ **không làm tròn**, thanh tiến độ chia từng kỳ (`dd/mm/yy`) kèm khóa xác nhận tuần tự & theo ngày đến hạn (**Vàng** = Đã nhận, **Đỏ** = Kỳ tới đã đến hạn, **Viền vàng mờ** = Chưa đến ngày nhận, **Xám mờ** = Chờ kỳ trước).
  - Giao diện thẻ gọn gàng không chú thích thừa; bộ chọn ngày Lịch Dương căn giữa đều, tự hiện gợi ý số tiền có dấu `.` (`100.000 vnđ`) dưới mọi ô nhập tiền.
- **Ẩn số tiền thông minh (Chế độ riêng tư)**: Mặc định che số tiền bằng **`******`** độ dài cố định trên `Dòng tiền`, các khoản tiền `Trừ dần` / `Định kỳ` và tự nhận diện đơn vị tiền tệ trên `Chỉ số` (*vnđ, đ, đồng, USD, $, EUR, triệu, tỷ...*; giữ nguyên chỉ số không phải tiền như `km`, `lần`). Bấm trực tiếp vào **`******`** để xem/ẩn riêng từng mục (tự ẩn lại sau **30 giây**, tự ẩn khi rời tab / ẩn app / khóa app); hỗ trợ công tắc **`Ẩn số tiền mặc định`** trong **Cài đặt**, công tắc ẩn riêng từng mục trong `TrackerModal`, và che số tiền xem trước/hộp thoại xác nhận `Dòng tiền`.
- **Nút thao tác đồng bộ toàn cục**: Bỏ chữ **`Sửa`** trên mọi dòng/thẻ, thống nhất cặp nút icon vuông **`[Sửa] [Xóa]`** trên cả Windows & Android.
- **Lịch sử lưu trữ hợp nhất**: Lưu trữ toàn bộ **Công việc**, **Sổ theo dõi (gồm `Dòng tiền`)** và **Lịch ghi nhớ** đã chủ động chọn **Xóa** trong `tasks.json` để xem lại, **Khôi phục** hoặc **Xóa vĩnh viễn** *(truy cập qua `Cài đặt → Lịch sử lưu trữ`, có 1 thanh lọc ngang duy nhất **`Tất cả · Công việc · Theo dõi · Ghi nhớ`**, không in số tiền gốc/lãi trực tiếp, kèm tombstone `purgedTasks`, `purgedTrackers`, `purgedMemos` chống hồi sinh khi đồng bộ Drive)*.
- **Lịch ghi nhớ Dương & Âm Việt Nam**:
  - Tab **`Lịch`** hiển thị song song Lịch Dương & Lịch Âm (Lịch Âm là tùy chọn bật/tắt toàn app); trên Windows mở rộng toàn chiều ngang với ô lịch lớn.
  - Mặc định hiển thị sẵn **cả ngày lễ Dương lịch & Âm lịch Việt Nam**, tự động cập nhật nguồn lễ online (nút `Cập nhật lễ`). Không chèn công việc thường vào Lịch.
  - Tạo ghi nhớ lặp hàng ngày/tuần/tháng/năm và tự sinh công việc nhắc trước hạn.
- **Nhắc nhở, Lịch lặp thông minh & Báo thức**: Hẹn giờ theo ngày, tuần, tháng, năm kèm âm báo, báo lại (Snooze), nhắc bù khi lỡ giờ và thông báo gốc trên Windows / Android. Công việc lặp lại hiển thị **`↻ Lần nhắc hôm nay` / `Lần nhắc tới`** (không dùng `dueDate` xa gây báo quá hạn ảo) và chỉ xuất hiện trong **`Cần chú ý`** khi đúng ngày nhắc hoặc đang báo lại; hoàn thành kỳ lặp hôm nay ghi nhận theo `completedOccurrenceDate` (có **`Hoàn tác`**).
- **Khung nổi Mini (`Cần chú ý`) & Khởi động cùng Windows**: Khi đóng (`×`) hoặc thu nhỏ (`_`), app thu về khung nổi *"Cần chú ý"* ở góc dưới phải theo giao diện Đen–Gold / Trắng ngà–Gold với vòng kiểm ưu tiên, bộ lọc **`Tất cả` / `Hôm nay`**, tự làm mới mỗi **30 giây**, nút **`+ Thêm việc`**, chế độ thu gọn thanh tiêu đề **`42px`** (bấm `^`/`v` hoặc nhấp đúp header) và mục *Ghi nhớ & Theo dõi* trong ngày (**không hiển thị số tiền**). Trong **`Cài đặt → Ứng dụng Windows`**, có thể bật *Khởi động cùng Windows* và chọn mở dưới dạng *Khung nổi Mini*, *Khay hệ thống* hoặc *Cửa sổ đầy đủ*. Khi chọn **Thoát hoàn toàn**, hệ thống tự lưu cục bộ (và đẩy Drive nếu đang bật), hiện popup xác nhận rồi mới đóng.
- **Bảo mật Android**: Khóa sinh trắc học (vân tay/khuôn mặt) và tùy chọn chặn chụp màn hình (`FLAG_SECURE`), `allowBackup="false"`, gỡ `ACCESS_LOCAL_NETWORK`, token mã hóa bằng **Android Keystore**.
- **Backup & Import Excel / CSV** *(trong **`Cài đặt → Lưu trữ`**)*: Xuất/nhập tệp `.xlsx` và `.csv` chuẩn tiếng Việt UTF-8 có dấu (tự kèm các sheet *Lịch ghi nhớ*, *Sổ theo dõi*, *Nhật ký theo dõi*, *Chi tiết dòng tiền* khi có dữ liệu).
- **Giao diện Sáng / Tối, Âm thanh & Chuyển động tinh tế**: Hỗ trợ đổi tức thì Đen–Gold / Trắng ngà–Gold; tích hợp sẵn bộ âm thanh giao diện **Vàng kim (Luxury Soft)** mặc định (hover chuột, click, chuyển tab, công tắc, mở/ẩn tiền, kéo thả, hoàn thành, xóa, cảnh báo) và hiệu ứng chuyển động GPU nhẹ nhàng (thẻ xuất hiện tuần tự, hiệu ứng tích chọn, thanh tiến độ mượt, biểu đồ vòng, tự tôn trọng chế độ giảm chuyển động). Tự lưu nháp form công việc/ghi nhớ; mọi thao tác đều **tự lưu cục bộ sau ~0,8 giây** và **tự đồng bộ Google Drive sau ~4 giây yên lặng**.

---

## Nơi lưu dữ liệu cục bộ (Windows)

- **Dữ liệu chính**: `%APPDATA%\com.sautask.personal\tasks.json` *(kèm bản sao dự phòng `tasks.backup.json`)*
- **Cài đặt riêng từng máy**: `%APPDATA%\com.sautask.personal\settings.json`
- **Token Google Drive** *(nếu sử dụng)*: `%APPDATA%\com.sautask.personal\gdrive.token.dpapi` *(mã hóa bằng **Windows DPAPI**)*

---

## Chế độ lưu trữ (`Cài đặt → Lưu trữ`)

1. **Mặc định trên máy**: Lưu trực tiếp trên thiết bị, chạy 100% offline.
2. **Thư mục tùy ý**: Chọn bất kỳ thư mục nào trên ổ cứng, OneDrive hoặc Google Drive for Desktop.
3. **Google Drive (API OAuth)**: Đồng bộ trực tiếp tệp `Sầu Task/tasks.json` qua Google Drive API v3 (quyền giới hạn `drive.file`) giữa Windows và Android.

### Hướng dẫn kết nối Google Drive nhanh
1. Tạo project tại [Google Cloud Console](https://console.cloud.google.com/) và bật **Google Drive API**.
2. Cấu hình **Google Auth Platform** với `Audience: External` và thêm 3 scope tối thiểu: `https://www.googleapis.com/auth/drive.file`, `openid`, `email`.
3. Thêm email vào **Test users** (hoặc điền link công khai rồi **Publish app** sang *In production*).
4. Tạo **OAuth Client ID** loại **Desktop app**, dán **Client ID** & **Client Secret** vào **Sầu Task → Cài đặt → Lưu trữ → Google Drive** rồi đăng nhập *(tích chọn **☑** ô quyền Google Drive)*.

*(Thu hồi quyền bất cứ lúc nào trong **Cài đặt → Ngắt kết nối** hoặc tại [Google Account Permissions](https://myaccount.google.com/permissions).)*

---

## Thành phần gói tải về

```text
sautask/
├── docs/                                # Trang chủ, Chính sách quyền riêng tư & ảnh giao diện
├── README.md                            # Hướng dẫn sử dụng (tệp này)
├── SHA256.txt                           # Mã kiểm tra toàn vẹn của sautask.exe
├── sautask.exe                          # Bản thực thi Portable Windows 64-bit
├── SauTask-v1.6.0-Android.apk           # Bản cài đặt Android arm64-v8a đã ký
└── SauTask-v1.6.0-Android-SHA256.txt    # Mã kiểm tra toàn vẹn của APK
```
