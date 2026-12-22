# Hồng Tâm cho Android (bản thử)

Hồng Tâm là game bắn súng AR: sân thật, đạn ảo. Mọi người cầm điện thoại đi lại trong phòng và bắn nhau qua camera. iPhone và Android vào chung một phòng được.

Repo này chỉ chứa tệp cài (APK) của bản thử cho Android.

## Tải

**[Tải bản mới nhất (hong-tam-android.apk)](https://github.com/elderblack/hong-tam-android/releases/latest/download/hong-tam-android.apk)**

Các bản khác: [Releases](https://github.com/elderblack/hong-tam-android/releases).

## Cài

1. Mở link tải ở trên ngay trên điện thoại Android.
2. Mở tệp vừa tải, cho phép "Cài ứng dụng không rõ nguồn" khi máy hỏi. Play Protect có thể cảnh báo vì app không đến từ CH Play.
3. Lần mở đầu, app xin quyền camera và có thể đưa sang CH Play để cài hoặc cập nhật "Google Play Services for AR" (ARCore).

## Cần

- Android 9 trở lên, máy có hỗ trợ ARCore ([danh sách máy](https://developers.google.com/ar/devices)).
- Mọi người chơi ở cùng một mạng Wi-Fi. Game không có máy chủ riêng: các máy nối thẳng với nhau trong mạng đó.

## Chơi

1. Một người bấm **Tạo phòng**, những người khác thấy phòng hiện ở cột bên phải thì bấm **Vào**.
2. Đặt máy mình sát cạnh máy chủ phòng, hai camera cùng hướng, giữ yên rồi bấm **Đồng bộ chạm máy**.
3. Đi bộ, đừng chạy: chạy thì súng bị khóa.

## Lưu ý

- Đây là bản thử sớm, ký bằng khóa debug, chưa có trên CH Play. Bản 1.0.0 mới được chạy thử trên máy tính, chưa được xác nhận trên điện thoại thật, nên có thể gặp lỗi. Mọi máy trong phòng phải cùng lên 1.0.0: máy còn bản 0.1 không vào chung phòng được.
- Nếu app gặp lỗi, nó hiện vết lỗi kèm nút **Chép lỗi** (ngay lúc đó hoặc ở lần mở sau). Chép rồi gửi cho người đã đưa bạn link này.
