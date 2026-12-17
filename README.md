# Exile Must Die — Godot 4 Project & GitHub Actions APK Build

Bộ file dự án khởi tạo cho **Godot 4.3** để tự động biên dịch file `.apk` kiến trúc `arm64-v8a` trên GitHub Actions.

## Cấu trúc thư mục
- `project.godot`: Cấu hình hiển thị, renderer `mobile` và nén texture `ETC2/ASTC`.
- `export_presets.cfg`: Preset xuất Android (`arm64-v8a`, package `com.exilemustdie.arpg`).
- `.github/workflows/build-apk.yml`: Workflow tự động tải Godot 4.3, Export Templates, tạo debug keystore, xuất APK và tải lên mục **Artifacts**.
- `scenes/Main.tscn`: Scene gốc gắn `Player` và `EnemySpawner`.
- `scripts/Player.gd`, `scripts/EnemySpawner.gd`, `scripts/SkillTree.gd`: Các script cốt lõi.
- `shaders/hit_flash.gdshader`: Shader hiệu ứng chớp sáng khi đánh trúng.

## Lưu ý khi build
- Đây là bộ khung mã nguồn và cấu hình để bạn mở trên Godot 4 hoặc đẩy lên GitHub chạy workflow; bạn có thể bổ sung thêm sprite, âm thanh, scene quái/boss và logic kỹ năng theo nhu cầu.
