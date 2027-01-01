# Sầu Task v1.5.0 – Portable (Windows 64-bit)

> **Đây là bản Portable dùng ngay — KHÔNG cần cài đặt!**
> Chỉ cần tải file `.zip` về, giải nén và mở **`sautask.exe`** là sử dụng được ngay.

![Giao diện Sầu Task](./docs/screenshot.png)

## Tải về nhanh

- **Tải trực tiếp bản Portable (.zip):** [Tải Sầu Task v1.5.0 Portable (.zip)](https://github.com/phanminhnhut1987/sautask/archive/refs/heads/main.zip)
- Hoặc bấm nút xanh **`<> Code` → `Download ZIP`** ở góc trên phải của trang này.

### Điểm mới trong v1.5.0
- **Kéo thả thay đổi vị trí cho mọi danh sách (Windows & Android)**: hỗ trợ kéo thả qua tay nắm **`⋮⋮`** (và phím mũi tên trên Desktop) cho **Công việc** (trong từng nhóm hoặc chế độ **`Thứ tự tùy chỉnh`**), **Hôm nay**, **Lịch ghi nhớ** (*Tất cả ghi nhớ*), và **Sổ theo dõi** (cả 4 tab, hỗ trợ lưới 2 cột); tự đồng bộ `sortOrder` qua Google Drive.
- **Tách thẻ giao diện riêng & nút icon `Sửa` đồng bộ**: mỗi mục hiển thị thành một thẻ bo tròn độc lập giống **Sổ theo dõi**, bỏ chữ `Sửa` để đồng bộ cặp nút icon vuông `[Sửa] [Xóa]`.
- **Ẩn số tiền thông minh (`******`)**: mặc định che số tiền độ dài cố định trên `Dòng tiền`, các khoản tiền `Trừ dần`/`Định kỳ`, và tự nhận diện đơn vị tiền tệ trên `Chỉ số` (*vnđ, đ, đồng, USD, triệu, tỷ...*; không che `km`, `lần`). Bấm trực tiếp vào `******` để xem/ẩn riêng từng mục (tự ẩn sau **30 giây**), có nút **`Đang ẩn tiền` / `Đang hiện tiền`** toàn cục, tự ẩn khi rời tab / ẩn app / khóa app, và công tắc tùy chọn trong **Cài đặt** & từng mục.
- **Hợp nhất `Lịch sử lưu trữ`**: lưu trữ cả **Công việc**, **Sổ theo dõi (gồm `Dòng tiền`)** và **Lịch ghi nhớ** đã xóa để **Khôi phục** hoặc **Xóa vĩnh viễn** an toàn (kèm 1 thanh lọc ngang duy nhất **`Tất cả · Công việc · Theo dõi · Ghi nhớ`**).

### Điểm mới trong v1.4.0
- **Giao diện Windows mới** đồng nhất phong cách đơn giản, hiện đại giống bản Android (Obsidian–Gold / Ivory–Gold), **Lịch mở rộng toàn chiều ngang** và tìm kiếm kính lúp hợp nhất trên Header.
- **Tùy chọn khởi động Windows**: chọn mở *Khung nhỏ Mini*, *Thu về khay*, hoặc *Mở cửa sổ đầy đủ* ngay trong `Cài đặt → Ứng dụng Windows`.
- **Thứ tự điều hướng mới** (Windows & Android): `Hôm nay → Công việc → Theo dõi → Lịch → Cài đặt`.
- **Lịch ghi nhớ gọn gàng**: bỏ 2 nút lọc `Lễ Dương` / `Lễ Âm`, mặc định hiển thị cả hai loại ngày lễ Việt Nam.
- **Sổ theo dõi & Dòng tiền**:
  - Hiện gợi ý số tiền có dấu chấm phân tách (`100.000 vnđ`) bên dưới mọi ô nhập tiền.
  - Đổi nhãn `Ngày vô` / `Ngày vào` → **`Bắt đầu`**, định dạng ngày kỳ `dd/mm/yy`.
  - Khóa nút **`Xác nhận`** kỳ chưa đến ngày nhận thực tế (`dueDate > hôm nay`) để tránh bấm nhầm.
  - Sửa lỗi trắng màn hình khi mở **`Nhật ký`** trên thẻ Dòng tiền.
- **Chọn ngày đồng bộ Lịch Dương** căn giữa đều trên mọi ô chọn trong Sổ theo dõi.

### Cách sử dụng (3 bước)
1. **Tải về** file `.zip` từ đường dẫn trên.
2. **Giải nén** ra thư mục bạn muốn trên máy tính (Windows 10 / 11 64-bit).
3. Chạy trực tiếp **`sautask.exe`** — không cần cài đặt, không cần quyền Administrator.

*(Lần đầu mở trên máy Windows mới, nếu **Windows SmartScreen** hiện cảnh báo "Windows protected your PC", hãy bấm **More info → Run anyway**.)*

### Kiểm tra tính toàn vẹn (`SHA-256`)
Đối chiếu file `sautask.exe` bằng PowerShell:
```powershell
Get-FileHash .\sautask.exe -Algorithm SHA256
```
Mã chuẩn nằm trong file `SHA256.txt` đi kèm (`5FE2051B17ED2F6F6BFA68FD140C1B1E45DFCEAC39B0423E3FD39851C0812D60` · `13,283,840 bytes`).

---

## Tính năng chính

- **Hôm nay (Tổng quan)**: 4 thẻ thống kê, biểu đồ `%` hoàn thành, thanh tiến độ theo 4 nhóm (*Cá nhân*, *Công ty*, *Học tập*, *Khác*) và danh sách *Cần làm ngay* / *Sắp tới 7 ngày*. Bấm trực tiếp vào từng công việc để mở chỉnh sửa nhanh.
- **Quản lý công việc (CRUD) & Tìm kiếm trên Header**: Bấm nút kính lúp **`🔍`** trên thanh tiêu đề để tìm kiếm tức thì (hỗ trợ tiếng Việt không dấu). Công việc đã hoàn thành vẫn nằm trong `Công việc` theo từng nhóm thời hạn.
- **Sổ theo dõi (4 chế độ tổng quát)**:
  - **Trừ dần / Số kỳ**: Theo dõi số kỳ/lượt đã dùng, còn lại và giá trị còn lại; bấm **`- 1`** có popup xác nhận kèm `Hoàn tác`.
  - **Chu kỳ định kỳ**: Tính hạn tiếp theo từ ngày thực hiện gần nhất, tùy chọn **`Tự gia hạn khi qua mốc`** (bật mặc định) và tự đẩy nhắc việc vào `Công việc`.
  - **Chỉ số & Nhật ký**: Ghi nhận số đo theo từng mốc thời gian, tự hiển thị rõ **`Mới nhất`** và **`So với lần trước`**.
  - **Dòng tiền / Lãi & Gốc**: Nhập tối giản 5 trường (tiền gốc, lãi suất, ngày bắt đầu, kỳ hạn, chu kỳ nhận lãi), tính chính xác từng kỳ **không làm tròn**, thanh tiến độ chia từng kỳ kèm khóa xác nhận tuần tự & theo ngày đến hạn (**Vàng** = Đã nhận, **Đỏ** = Kỳ đến hạn có thể xác nhận, **Viền vàng mờ** = Kỳ tới chưa đến ngày nhận, **Xám mờ** = Chờ kỳ trước).
  - Tất cả thẻ và dòng nhật ký đã ghi nhận đều hỗ trợ cặp nút **`[Sửa] [Xóa]`** đồng nhất trên cả Windows & Android (thanh menu dưới cùng Android gồm: *Hôm nay*, *Việc*, *Theo dõi*, *Lịch*, *Cài đặt*).
- **Lịch sử lưu trữ (Công việc, Sổ theo dõi & Ghi nhớ đã xóa)**: Mọi mục bạn chủ động chọn **Xóa** đều được lưu trữ an toàn trong `tasks.json` để xem lại, **Khôi phục** hoặc **Xóa vĩnh viễn** *(truy cập qua `Cài đặt → Lịch sử lưu trữ` trên cả Windows & Android; có tombstone `purgedTasks`, `purgedTrackers`, `purgedMemos` chống hồi sinh khi đồng bộ Drive)*.
- **Lịch ghi nhớ Dương & Âm Việt Nam**:
  - Hiển thị song song Lịch Dương & Lịch Âm (Lịch Âm là tùy chọn bật/tắt trong toàn app); trên Windows mở rộng toàn chiều ngang với ô lịch lớn dễ quan sát.
  - Tích hợp sẵn **cả ngày lễ Dương lịch & Âm lịch Việt Nam**, tự động cập nhật nguồn lễ online mỗi lần mở app (nút `Cập nhật lễ`).
  - Tạo ghi nhớ lặp hàng ngày/tuần/tháng/năm và tự sinh công việc nhắc trước hạn.
- **Nhắc nhở & Báo thức**: Hẹn giờ theo ngày, tuần, tháng, năm kèm âm báo, báo lại (Snooze), nhắc bù khi lỡ giờ và thông báo góc màn hình Windows.
- **Khung nổi Mini & Khởi động cùng Windows**: Khi đóng (`×`) hoặc thu nhỏ (`_`), app thu về khung nổi *"Cần chú ý"* ở góc dưới phải. Trong **`Cài đặt → Ứng dụng Windows`**, bạn có thể bật *Khởi động cùng Windows* và chọn mở dưới dạng *Khung nổi Mini*, *Khay hệ thống* hoặc *Cửa sổ đầy đủ*. Khi chọn **Thoát hoàn toàn**, hệ thống luôn tự động lưu cục bộ (và đẩy Drive nếu đang bật), hiện popup xác nhận rồi mới đóng.
- **Backup & Import Excel / CSV** *(trong **`Cài đặt → Lưu trữ`**)*: Xuất/nhập tệp `.xlsx` và `.csv` chuẩn tiếng Việt UTF-8 có dấu (tự kèm các sheet *Lịch ghi nhớ*, *Sổ theo dõi*, *Nhật ký theo dõi*, *Chi tiết dòng tiền* khi có dữ liệu).
- **Giao diện Sáng / Tối & Tự lưu thông minh 2 tầng**: Hỗ trợ đổi tức thì Đen–Gold / Trắng ngà–Gold; tự lưu nháp form công việc/ghi nhớ. Mọi thao tác thêm/sửa/xóa/khôi phục đều **tự lưu cục bộ sau ~0.8 giây** và **tự đồng bộ Google Drive sau ~4 giây yên lặng** (bỏ chu kỳ chờ 5 phút cũ).

---

## Nơi lưu dữ liệu cục bộ (Windows)

Ứng dụng **không** cần quyền Administrator và **không** tự ghi vào Startup Registry khi mở lần đầu (bạn có thể tự bật *Khởi động cùng Windows* trong **Cài đặt → Ứng dụng Windows** nếu muốn dùng trên máy cố định):

- **Dữ liệu chính** (Công việc, Lịch sử, Lịch ghi nhớ & Sổ theo dõi): `%APPDATA%\com.sautask.personal\tasks.json` *(kèm bản sao dự phòng `tasks.backup.json`)*
- **Cài đặt riêng từng máy** (giao diện, âm thanh, chế độ lưu trữ): `%APPDATA%\com.sautask.personal\settings.json`
- **Token Google Drive** *(nếu sử dụng)*: `%APPDATA%\com.sautask.personal\gdrive.token.dpapi` *(được mã hóa bằng **Windows DPAPI**, chỉ giải mã được trên đúng tài khoản Windows và đúng máy đã đăng nhập)*

---

## Chế độ lưu trữ (`Cài đặt → Lưu trữ`)

1. **Mặc định trên máy**: Lưu trực tiếp trong `%APPDATA%`, chạy 100% offline.
2. **Thư mục tùy ý**: Chọn bất kỳ thư mục nào trên ổ cứng, OneDrive hoặc Google Drive for Desktop.
3. **Google Drive (API OAuth)**: Đồng bộ trực tiếp tệp `Sầu Task/tasks.json` qua Google Drive API v3 (quyền giới hạn `drive.file`) để dùng chung giữa nhiều máy tính Windows và ứng dụng Android về sau.

### Cơ chế chống ghi đè & tự động lưu 2 tầng (Hybrid)
- **Tự lưu & đồng bộ thông minh (Windows & Android)**:
  - **Tầng 1 — Lưu cục bộ (`~0.8 giây`)**: Mọi thao tác thêm/sửa/xóa/hoàn thành/khôi phục công việc hoặc ghi nhớ đều tự ghi nguyên tử xuống `tasks.json` sau 0.8 giây (xóa vĩnh viễn được đẩy ngay lập tức).
  - **Tầng 2 — Đồng bộ Google Drive (`~4 giây yên lặng`)**: Khi bật Google Drive, ứng dụng gộp các thao tác liên tiếp rồi tự tải bản mới nhất → gộp thông minh → đẩy lên sau 4 giây không có thay đổi mới (không còn chờ chu kỳ cố định 5 phút).
  - **Khi mất mạng / token hết hạn**: Tự chuyển sang lưu cục bộ an toàn (hiện cảnh báo vàng hổ phách ở thanh bên và popup khi thoát), **chỉ tự thử lại khi có mạng trở lại** (hoặc kiểm tra lại mỗi 60 giây khi còn thay đổi offline chưa đẩy). Không bao giờ làm mất dữ liệu đang soạn.
- **Kết nối máy mới lần đầu**: App luôn đọc `Sầu Task/tasks.json` trên Drive trước và hiện 3 lựa chọn với mặc định an toàn: **`Dùng file trên Drive (Mặc định)`** / **`Gộp 2 bên theo mới nhất`** / **`Ghi đè lên Drive`**.
- **Quy tắc gộp hàng ngày**: `updatedAt` *Last-Write-Wins*, giữ cờ xóa mềm `isDeleted`, giữ dấu xóa vĩnh viễn ẩn danh (`purgedTasks`, `purgedTrackers`, `purgedMemos`), giữ `sortOrder`/`maskValue`, và gộp `generatedOccurrences` tránh sinh trùng việc từ Lịch ghi nhớ.

---

## Hướng dẫn thiết lập Google Drive API OAuth (Theo giao diện Google Auth Platform)

Mỗi người dùng tự tạo **1 OAuth Client miễn phí** trên tài khoản Google Cloud của mình (không dùng chung key của người khác).

### Bước 1 — Tạo Project & bật Google Drive API
1. Truy cập [Google Cloud Console](https://console.cloud.google.com/) và tạo 1 project mới với **tên project của bạn**.
2. Vào **APIs & Services → Library** → tìm **Google Drive API** → bấm **Enable**.
3. Kiểm tra lại trạng thái phải hiển thị **Enabled** (`drive.googleapis.com`).

### Bước 2 — Cấu hình Google Auth Platform (`Branding`)
1. Vào **Google Auth Platform → Overview** (nếu lần đầu mở sẽ bấm **Get started**):
   - **App name**: nhập tên ứng dụng của bạn
   - **User support email**: chọn email của bạn
   - **Audience**: chọn **External**
   - **Developer contact information**: nhập email liên hệ của bạn
2. Trong mục **Branding**:
   - Nếu chỉ dùng ở chế độ **Testing**, bạn có thể để trống *App domain*.
   - Nếu muốn bấm **Publish app** (chuyển sang *In production* để không bị hết hạn đăng nhập sau 7 ngày), Google **bắt buộc** điền 2 đường dẫn trang web công khai thật:
     - **Application home page**: nhập đường dẫn trang chủ của bạn
     - **Application privacy policy link**: nhập đường dẫn chính sách quyền riêng tư của bạn
     - **Authorized domains**: thêm tên miền tương ứng với 2 đường dẫn trên
   - *(Lưu ý: nếu tải App logo lên, Google có thể nhắc gửi xác minh nếu phát hành công khai; với nhu cầu cá nhân có thể bỏ logo cho gọn.)*
   - Bấm **Save**.

### Bước 3 — Khai báo đúng quyền truy cập (`Data Access`)
1. Vào **Google Auth Platform → Data Access** → bấm **Add or remove scopes**.
2. Thêm đúng các quyền tối thiểu sau rồi bấm **Save**:
   - `https://www.googleapis.com/auth/drive.file` *(chỉ đọc/ghi thư mục `Sầu Task` do chính ứng dụng tạo)*
   - `openid`
   - `email`
3. **Không** chọn quyền rộng `.../auth/drive`.

### Bước 4 — Chọn chế độ phát hành (`Audience`)
- **Cách A — Chế độ `Testing` (nhanh nhất, không cần trang web):**
  1. Trong **Google Auth Platform → Audience**, kéo xuống mục **Test users**.
  2. Bấm **+ Add users**, nhập chính xác email tài khoản Google bạn sẽ dùng đăng nhập → bấm **Save**.
  3. Đợi ~30–60 giây. *(Lưu ý: ở chế độ `Testing`, Google sẽ yêu cầu bấm **Đăng nhập lại** khoảng mỗi **7 ngày**.)*
- **Cách B — Chế độ `In production` (không còn hết hạn 7 ngày):**
  1. Sau khi điền đủ *Home page* + *Privacy policy* ở Bước 2, quay lại **Audience**.
  2. Bấm **Publish app → Confirm** (không cần gửi xét duyệt xác minh nếu chỉ dùng cá nhân).

### Bước 5 — Tạo `OAuth Client ID` loại **Desktop app**
1. Vào **Google Auth Platform → Clients** → bấm **+ Create client** *(hoặc **APIs & Services → Credentials → Create Credentials → OAuth client ID**)*.
2. **Application type**: chọn **Desktop app**.
3. Nhập **tên client của bạn** → bấm **Create**.
4. Sao chép **Client ID** và **Client Secret** (Google thường yêu cầu kèm Client Secret cho ứng dụng Desktop). *Tuyệt đối không chia sẻ 2 mã này cho người khác hoặc đưa lên mạng.*

### Bước 6 — Kết nối trong Sầu Task
1. Mở **Sầu Task → Cài đặt → Lưu trữ → Google Drive**.
2. Dán **Client ID** và **Client Secret** → bấm **Đăng nhập Google**.
3. Trên trình duyệt:
   - Nếu app ở chế độ *In production* chưa gửi xác minh, Google hiện cảnh báo *"Google hasn't verified this app"* → bấm **Advanced → Go to `<tên ứng dụng của bạn>` (unsafe)** *(an toàn vì chính bạn là chủ project đó)*.
   - **Quan trọng nhất:** trên màn hình cấp quyền, phải **đánh dấu tích (☑)** vào ô quyền **Google Drive** (*"Xem, chỉnh sửa, tạo và xóa chỉ những tệp Google Drive cụ thể mà bạn sử dụng với ứng dụng này"*) rồi mới bấm **Continue**.
4. Quay lại Sầu Task, chọn 1 trong 3 cách áp dụng dữ liệu → nhãn **Đang dùng** chuyển sang **Google Drive** là hoàn tất.

*(Có thể thu hồi quyền bất cứ lúc nào trong **Cài đặt → Ngắt kết nối** hoặc tại [Google Account Permissions](https://myaccount.google.com/permissions).)*

### Xử lý nhanh lỗi thường gặp

| Thông báo lỗi | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| **`403: access_denied`** | App đang ở `Testing` nhưng chưa thêm email vào danh sách thử nghiệm | Vào **Audience → Test users → + Add users**, thêm email của bạn → **Save**, đợi ~1 phút rồi thử lại |
| **`HTTP 403` — chưa cấp đủ quyền Google Drive** | Lúc đăng nhập chưa tích ô vuông quyền Google Drive, hoặc thiếu scope trong `Data Access` | Bấm **Đổi tài khoản**, đảm bảo **tích chọn (☑)** ô quyền Google Drive; kiểm tra mục `Data Access` đã có `drive.file` |
| **Cần đăng nhập lại sau ~7 ngày** | Project Google Cloud đang ở chế độ `Testing` | Bấm **Đăng nhập lại** (mất vài giây), hoặc điền link công khai ở **Branding** rồi **Publish app** sang `In production` |
| **Windows SmartScreen cảnh báo lần đầu** | File Portable chưa mua chứng chỉ ký số thương mại | Bấm **More info → Run anyway** (đối chiếu mã hash trong `SHA256.txt` nếu cần) |

---

## Thành phần gói tải về

```text
sautask/
├── docs/          # Trang chủ & Chính sách quyền riêng tư
├── README.md      # Hướng dẫn sử dụng (tệp này)
├── SHA256.txt     # Mã kiểm tra toàn vẹn của sautask.exe
└── sautask.exe    # Bản thực thi Portable Windows 64-bit (dùng ngay)
```
