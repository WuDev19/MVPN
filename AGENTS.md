# AGENTS.md — Quy tắc phát triển dự án `my_vpn`

Tài liệu này định nghĩa các quy ước kiến trúc, tiêu chuẩn mã nguồn, bảo mật và quy trình kiểm chứng mà mọi AI agent và lập trình viên phải tuân thủ khi làm việc trên repository này.

---

## 1. Tổng quan dự án

- **Tên ứng dụng:** `my_vpn` (ứng dụng VPN đa nền tảng viết bằng Flutter)
- **Nền tảng mục tiêu:** Android (`android/`, Kotlin, Gradle Kotlin DSL, Java 17) và iOS (`ios/`, Swift)
- **SDK:** Dart `^3.10.3`, Flutter SDK
- **Linter:** `flutter_lints ^6.0.0` (cấu hình tại `analysis_options.yaml`)

---

## 2. Lệnh thường dùng & Cổng kiểm tra bắt buộc

Trước khi báo hoàn thành bất kỳ thay đổi mã nguồn nào, bắt buộc chạy và đảm bảo pass:

```bash
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

Khi dự án sử dụng code generation (ví dụ `riverpod_generator`, `freezed`, `json_serializable`, `pigeon`):

```bash
dart run build_runner build --delete-conflicting-outputs
```

Quy tắc kiểm chứng:
- Không để phát sinh lỗi hoặc cảnh báo mới từ `flutter analyze`.
- Không bỏ qua hoặc xóa test cũ để làm xanh kết quả test.
- Nếu thay đổi có đụng đến native Android/iOS, kiểm tra build tương ứng khi môi trường cho phép (ví dụ `flutter build apk --debug`).

---

## 3. Kiến trúc & Cấu trúc thư mục

Dự án áp dụng **Feature-first + Clean Architecture** kết hợp **Riverpod**.

### 3.1. Cấu trúc thư mục `lib/`

```text
lib/
├── main.dart
├── app/                     # App root, router, bootstrap, DI/ProviderScope
├── core/                    # Hạ tầng dùng chung không gắn riêng feature nào
│   ├── constants/
│   ├── error/               # Failure, AppException, error mapping
│   ├── logging/             # Safe logger (ẩn dữ liệu nhạy cảm)
│   ├── network/             # HTTP client, interceptors
│   ├── platform/            # Native bridge contracts (MethodChannel/EventChannel/Pigeon)
│   ├── storage/             # Secure storage wrapper
│   ├── theme/
│   └── utils/
├── shared/                  # Widget, model, provider dùng chung giữa nhiều feature
└── features/
    └── <feature_name>/      # Ví dụ: vpn, servers, settings, auth
        ├── domain/
        │   ├── entities/    # Immutable domain models (thuần Dart)
        │   ├── repositories/# Abstract repository / engine contracts
        │   └── usecases/    # Chỉ tạo khi có nghiệp vụ rõ ràng, tránh boilerplate thừa
        ├── data/
        │   ├── datasources/ # Local, remote, native VPN engine implementation
        │   ├── models/      # DTO / serialization + mapper sang domain entity
        │   └── repositories/# Triển khai repository từ tầng domain
        └── presentation/
            ├── providers/   # Riverpod Notifier / AsyncNotifier / providers
            ├── screens/     # Các màn hình chính
            └── widgets/     # Widget cục bộ của feature
```

### 3.2. Quy tắc phụ thuộc

- Chiều phụ thuộc nghiêm ngặt: `presentation -> domain <- data`.
- **Tầng `domain` phải thuần Dart:** tuyệt đối không import `package:flutter/material.dart`, `package:flutter/widgets.dart`, tầng `data/`, tầng `presentation/`, hay plugin native cụ thể.
- **Tầng `presentation` không được gọi trực tiếp** `data/datasources`, HTTP client, secure storage hoặc `MethodChannel`/`EventChannel`. Mọi truy cập dữ liệu phải đi qua provider/repository.
- **Cách ly giữa các feature:** không import trực tiếp `data/` hay `presentation/` của feature khác; chỉ chia sẻ qua `domain` contract, `shared/` hoặc `core/`.
- **Độc lập giao thức VPN:** mọi tương tác với core VPN (WireGuard, OpenVPN, Sing-box/Xray, v.v.) phải đi qua abstraction ở tầng `domain` (ví dụ `VpnEngine` / `VpnRepository`) để có thể thêm hoặc thay thế giao thức mà không ảnh hưởng đến UI.

---

## 4. Quy tắc Riverpod & Quản lý trạng thái

- Ưu tiên `Notifier` và `AsyncNotifier` (hoặc `@riverpod` nếu dự án bật `riverpod_generator`). Tránh dùng `StateProvider` cho logic phức tạp và không dùng `setState` cho trạng thái chia sẻ toàn ứng dụng.
- Dùng `ref.watch` trong `build()` để lắng nghe thay đổi UI; dùng `ref.read` trong callback/event handler; dùng `ref.listen` cho side-effect (SnackBar, Dialog, điều hướng).
- Luôn xử lý đầy đủ cả 3 trạng thái của `AsyncValue` (`data`, `loading`, `error`), không nuốt lỗi âm thầm.
- Mọi `StreamSubscription`, `Timer`, hoặc tài nguyên mở trong provider phải được giải phóng trong `ref.onDispose`.
- Trạng thái kết nối VPN (`disconnected`, `connecting`, `connected`, `disconnecting`, `error`) phải đồng bộ một chiều từ nguồn sự thật (native VPN service), không suy đoán trạng thái giả ở tầng UI.

---

## 5. Quy tắc Dart & Flutter

- **Đặt tên:** file dùng `snake_case.dart`; class/enum/typedef dùng `UpperCamelCase`; biến/hàm/provider dùng `lowerCamelCase`.
- **Linter:** tuân thủ nghiêm `analysis_options.yaml`. Không tắt rule toàn cục; nếu buộc phải dùng `// ignore: <rule>` cho một dòng, phải kèm lý do rõ ràng ngay bên cạnh.
- **Widget:**
  - Tách UI lớn thành các `StatelessWidget` / `ConsumerWidget` nhỏ thay vì viết hàm helper trả về `Widget`.
  - Dùng `const` constructor ở mọi nơi có thể.
  - Luôn kiểm tra `context.mounted` trước khi dùng `BuildContext` sau các thao tác `await`.
- **Xử lý lỗi:** tầng `data` bắt exception kỹ thuật và chuyển đổi sang kiểu `Failure` có cấu trúc ở tầng `domain`; tầng `presentation` chỉ hiển thị thông báo thân thiện cho người dùng.
- **Logging:** cấm dùng `print()`. Dùng logger tập trung trong `core/logging/` và chỉ bật log chi tiết ở chế độ debug.
- **Đa ngôn ngữ (l10n):** tránh hardcode chuỗi UI rải rác; gom chuỗi về hệ thống localization khi dự án kích hoạt l10n.

---

## 6. Tích hợp Native (Android & iOS)

- **Android (`android/`):**
  - Viết bằng Kotlin, cấu hình Gradle bằng Kotlin DSL (`.kts`).
  - Mọi tích hợp `VpnService`, foreground service và quyền hệ thống phải khai báo tối thiểu cần thiết trong `AndroidManifest.xml` và xin quyền runtime đúng quy trình Android.
  - Giữ tương thích với phiên bản Android SDK mục tiêu trong `android/app/build.gradle.kts`.
- **iOS (`ios/`):**
  - Viết bằng Swift. Nếu sử dụng `NEPacketTunnelProvider`, giữ đồng bộ cấu hình App Groups, entitlements và `Info.plist` giữa `Runner` và Network Extension.
- **Native Bridge:**
  - Tập trung toàn bộ kênh giao tiếp (`MethodChannel`, `EventChannel`, `Pigeon`, hoặc `FFI`) tại `lib/core/platform/` hoặc `data/datasources/`.
  - Định nghĩa hằng số cho tên channel, tên method, mã lỗi và validate dữ liệu đầu vào/đầu ra ở cả hai phía Dart và Native.
- **Lưu ý phát hành:** `applicationId` (`com.example.my_vpn`) và signing config trong `android/app/build.gradle.kts` hiện đang là mặc định của template — cần thay bằng thông tin production trước khi build release.

---

## 7. Bảo mật & Quyền riêng tư (Đặc thù ứng dụng VPN)

Các quy tắc sau mang tính **bắt buộc tuyệt đối**:

- **Không lộ bí mật trong mã nguồn:** tuyệt đối không commit private key, pre-shared key, token, certificate, cấu hình server thật, keystore, file `.env` chứa secret hoặc thông tin ký bản phát hành vào repository.
- **Không log dữ liệu nhạy cảm:** cấm ghi log private key, access/refresh token, mật khẩu, cấu hình tunnel chứa khóa, DNS query, lưu lượng mạng hoặc địa chỉ IP thật của người dùng ra console, file log hay dịch vụ crash report.
- **Lưu trữ an toàn:** mọi khóa bí mật, token và cấu hình VPN nhạy cảm phải lưu qua secure storage của hệ điều hành (Android Keystore / iOS Keychain), không lưu dạng plaintext trong `SharedPreferences` hay file thường.
- **Truyền tải an toàn:** mọi yêu cầu API điều khiển phải dùng HTTPS/TLS; tuyệt đối không bỏ qua kiểm tra chứng chỉ SSL/TLS trên bản release.
- **Trung thực trạng thái bảo vệ:** không hiển thị trạng thái "Đã kết nối / Đang bảo vệ" nếu tunnel native chưa thực sự thiết lập hoặc đã ngắt kết nối.

---

## 8. Quy tắc Testing

- Cấu trúc thư mục `test/` phản chiếu cấu trúc của `lib/`.
- **Unit test:** bắt buộc cho domain logic, bộ parse/validate cấu hình VPN, error mapping, và chuyển đổi trạng thái trong Riverpod `Notifier`/`AsyncNotifier`.
- **Widget test:** kiểm thử các màn hình và luồng người dùng cốt lõi (kết nối/ngắt kết nối, chọn máy chủ, hiển thị lỗi/loading).
- **Cô lập phụ thuộc:** mock toàn bộ native channel, VPN engine và network trong test; test phải chạy độc lập, ổn định, không phụ thuộc kết nối internet hay tunnel VPN thật.

---

## 9. Quy tắc làm việc của AI Agent

1. **Đọc trước khi sửa:** kiểm tra file liên quan, `pubspec.yaml` và `analysis_options.yaml` trước khi đề xuất hoặc viết code.
2. **Thay đổi tối thiểu, đúng phạm vi:** không refactor tràn lan hoặc sửa các phần không liên quan đến yêu cầu hiện tại.
3. **Quản lý dependency chặt chẽ:** chỉ thêm package vào `pubspec.yaml` khi thật sự cần thiết; ưu tiên package phổ biến, ổn định, hỗ trợ Dart 3 và tương thích Android + iOS.
4. **Không bịa đặt thông tin kỹ thuật:** không giả định tên API, plugin hoặc cấu hình native chưa kiểm chứng trong dự án.
5. **Cập nhật tài liệu:** khi thay đổi kiến trúc, thêm package cốt lõi (ví dụ `flutter_riverpod`, `go_router`, `freezed`, thư viện VPN) hoặc đổi quy trình build/test, cập nhật lại `AGENTS.md` tương ứng.

## 10. Nguyên tắc làm việc

Trước khi thực hiện BẤT KỲ thay đổi nào, bạn PHẢI:
PHÂN TÍCH yêu cầu và liệt kê chi tiết từng thay đổi bạn dự định thực hiện:
File nào sẽ bị sửa / tạo mới / xoá
Logic hoặc cấu trúc nào thay đổi
Lý do cho từng thay đổi

DỪNG LẠI và hỏi: "Bạn có đồng ý với kế hoạch này không?"
Chỉ thực hiện SAU KHI tôi trả lời "đồng ý" hoặc "ok".

Nếu tôi yêu cầu chỉnh sửa kế hoạch, hãy cập nhật và hỏi lại trước khi làm.
