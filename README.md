# Vietnam Glass Widget

Widget Android Kotlin hiển thị đồng hồ, ngày dương/lịch âm Việt Nam, thời tiết, bản đồ Việt Nam, pin, tốc độ mạng và QR tài khoản.

## Công nghệ

- Android API 26+; kiểm thử mục tiêu Android 12–15.
- Kotlin + `AppWidgetProvider` + `RemoteViews`.
- Lịch âm Việt Nam tính trực tiếp bằng thuật toán Hồ Ngọc Đức, múi giờ UTC+7.
- Không cần backend. Thời tiết mẫu được cấu hình trong `WeatherData.kt` để có thể thay bằng API sau này.

## Cấu trúc chính

```text
app/src/main/java/com/example/vietnamglasswidget/
├── MainActivity.kt
├── data/WeatherData.kt
├── lunar/LunarCalendar.kt
├── widget/VietnamGlassWidget.kt
└── widget/WidgetUpdateScheduler.kt

app/src/main/res/
├── drawable/                  # nền kính, icon và placeholder map/QR
├── layout/widget_vietnam_glass.xml
├── values/{colors,dimens,strings,styles}.xml
└── xml/widget_info.xml
```

## Thay bản đồ và QR

1. Chuẩn bị hai ảnh PNG/WebP có nền trong suốt:
   - Bản đồ phát sáng: `ic_vietnam_map.png`
   - QR tài khoản: `ic_qr_account.png`
2. Chép đè vào `app/src/main/res/drawable-nodpi/` với đúng tên file, chữ thường và dấu gạch dưới.
3. Không cần sửa Kotlin. Placeholder vector hiện tại chỉ để project build được ngay.

QR phải là ảnh QR thật do bạn tạo từ ứng dụng ngân hàng/ví. Widget chỉ hiển thị ảnh; không tự sinh mã QR.

## Cấu hình app ngân hàng/ví

Mở `app/src/main/java/com/example/vietnamglasswidget/widget/VietnamGlassWidget.kt`, sửa:

```kotlin
private const val ACCOUNT_APP_PACKAGE = "com.example.bank"
```

Nếu để chuỗi rỗng, thao tác sẽ mở màn hình cấu hình ứng dụng thay vì cố mở package. Package name phải là package thật đã cài trên điện thoại. Nếu app yêu cầu deep-link riêng, thay `launchAccountApp()` bằng Intent/deep-link của app đó.

## Cấu hình thời tiết

Sửa các giá trị trong `data/WeatherData.kt`. Bản mẫu mặc định là Hà Nội, 25°C, Rain. Để kết nối API thời tiết thật, thêm permission/network client và cập nhật `WeatherData` trong `VietnamGlassWidget.onUpdate()`; không nên gọi mạng trực tiếp trong `RemoteViews`.

## Build và cài

1. Mở thư mục `/home/ubuntu/AndroidGlassWidget` bằng Android Studio.
2. Chờ Gradle Sync.
3. Chọn thiết bị Android 8.0+ hoặc emulator.
4. Chạy `app` để cài activity.
5. Nhấn giữ màn hình chính → Widgets → Vietnam Glass Widget → kéo widget ra màn hình.
6. Cấp quyền thông báo nếu Android yêu cầu (project hiện không bắt buộc notification permission).

Lệnh terminal tương đương:

```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Tốc độ mạng là giá trị ước lượng từ chênh lệch tổng byte nhận qua `TrafficStats` giữa các lần cập nhật; lần cập nhật đầu tiên có thể hiển thị `-- Mbps`.
