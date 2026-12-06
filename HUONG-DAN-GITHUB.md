# SignGboard — Hướng dẫn ném lên GitHub để lấy IPA (chỉ cần iPhone)

Tên app đã sửa đúng là **SignGboard** (SignDev + Gboard), không phải "SignGbroah".
Bundle ID: `com.hoang.signgboard` — Bàn phím: `com.hoang.signgboard.keyboard`

## Bước 0 — Giải nén file ZIP
1. Mở file `SignGboard-iOS.zip` em tải về, giải nén ra sẽ có thư mục `SignGboard/` và file này.
2. Trong thư mục `SignGboard/` phải có: `SignGboard.xcodeproj/`, `SignGboard/`, `Keyboard/`, `Shared/`, `.github/workflows/build-ipa.yml`.

## Bước 1 — Tạo repo trên GitHub (bằng Safari trên iPhone)
1. Vào [github.com](https://github.com), đăng nhập (tạo tài khoản miễn phí nếu chưa có).
2. Bấm dấu **+** góc trên > **New repository**.
3. Tên repo: `SignGboard`, chọn **Public**, bấm **Create repository**.
4. Ở trang repo mới, bấm **uploading an existing file**.
5. Bấm **choose your files**, chọn **toàn bộ file trong thư mục `SignGboard/`** (kéo chọn hết, kể cả thư mục ẩn `.github` — nếu Safari không cho chọn thư mục ẩn, hãy nén thư mục `SignGboard/` thành ZIP rồi upload file ZIP đó, sau đó... xem lưu ý dưới).
   - Cách chắc nhất trên iPhone: dùng app **Files**, nén thư mục `SignGboard/` thành ZIP, rồi upload ZIP đó lên GitHub, sau đó trên máy tính/GitHub web giải nén? GitHub web không tự giải nén ZIP.
   - **Cách khuyên dùng:** tải app **GitHub** trên App Store, hoặc dùng trình duyệt Safari ở chế độ Desktop, chọn nhiều file cùng lúc để upload. Cần upload đủ: `SignGboard.xcodeproj/project.pbxproj`, `SignGboard.xcodeproj/xcshareddata/xcschemes/SignGboard.xcscheme`, các file `.swift`, `Info.plist`, `*.entitlements`, `Assets.xcassets/AppIcon.appiconset/*`, `.github/workflows/build-ipa.yml`.
6. Bấm **Commit changes** (nút xanh).

> Mẹo: nếu upload thiếu file ẩn `.github`, workflow sẽ không chạy. Kiểm tra trong repo phải thấy thư mục `.github/workflows/build-ipa.yml`.

## Bước 2 — Chạy build trên GitHub Actions
1. Trong repo, bấm tab **Actions** (nếu nó hỏi bật Actions thì bấm **I understand... / Enable**).
2. Bên trái chọn **Build SignGboard IPA**.
3. Bấm **Run workflow** > **Run workflow** (chọn nhánh `main`).
4. Đợi khoảng 5–15 phút. Workflow sẽ tự:
   - Kiểm tra đủ file, đúng scheme `SignGboard`, đúng bundle ID.
   - Chạy `xcodebuild -list`, nếu fail thì **tự thử lại tới 3 lần**.
   - Build IPA, nếu fail thì **tự thử lại tới 3 lần** (mỗi lần cách nhau 60 giây).
   - Đóng gói `SignGboard-unsigned.ipa` và upload lên.
5. Nếu thấy dấu ✅ màu xanh là thành công. Nếu thấy ❌ đỏ, bấm vào job, kéo xuống xem log ở bước nào fail, chụp màn hình gửi anh để sửa.

## Bước 3 — Tải IPA về
1. Ở trang chạy workflow thành công, kéo xuống cuối trang, mục **Artifacts**, bấm **SignGboard-unsigned-ipa** để tải về.
2. File tải về là file ZIP chứa `SignGboard-unsigned.ipa` — giải nén trong app Files ra file `.ipa`.

## Bước 4 — Ký IPA rồi cài (dùng chứng chỉ của em)
IPA này là **unsigned** (chưa ký), iPhone không cài trực tiếp được.
1. Mở web **SignDev** của em, hoặc app **ESign / SideStore**.
2. Chọn file `SignGboard-unsigned.ipa`, ký bằng chứng chỉ của em (P12 + provision, hoặc Apple ID miễn phí — tối đa 3 app, 7 ngày).
3. Cài lên iPhone, mở app **SignGboard** 1 lần để nó lưu cài đặt.

## Bước 5 — Bật bàn phím & đặt làm mặc định
1. Vào **Cài đặt > Cài đặt chung > Bàn phím > Bàn phím > Thêm bàn phím mới > SignGboard**.
2. Bấm vào **SignGboard**, bật **Cho phép truy cập đầy đủ** (cần cho clipboard và đồng bộ cài đặt).
3. Muốn làm mặc định: ở màn hình **Bàn phím**, bấm **Sửa**, kéo **SignGboard** lên đầu danh sách, bấm **Xong**.
4. Khi gõ, giữ nút 🌐 để đổi qua lại với bàn phím Apple. Trong bàn phím SignGboard: bấm 😀 để mở emoji, 📋 để mở clipboard, 123 để mở số/ký hiệu.

## Nếu build fail
- Workflow đã tự thử lại 3 lần ở bước `xcodebuild -list` và bước build.
- Lỗi hay gặp nhất: thiếu file khi upload (nhất là `.github` hoặc `xcshareddata/xcschemes`), hoặc tên scheme sai. Kiểm tra lại Bước 1, upload đủ file rồi chạy lại workflow.
- Lỗi `CODE_SIGNING` / chứng chỉ: không sao, vì workflow đã đặt `CODE_SIGNING_ALLOWED=NO` — IPA ra là unsigned, ký sau bằng ESign/SideStore.
- Vẫn fail thì chụp toàn bộ log lỗi gửi anh.
