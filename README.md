# Tin Thế Giới (Tauri, không dùng Electron)
Cách 1 - không cài gì: tạo repo GitHub, tải toàn bộ thư mục này lên, vào tab Actions > build > Run workflow. Khi xong, tải file .exe ở mục Artifacts.
Cách 2 - build trên máy Windows: cài Rust (rustup.rs) và Microsoft C++ Build Tools, rồi chạy:
  cargo install tauri-cli --version "^2" --locked
  cargo tauri build
File cài đặt nằm ở src-tauri/target/release/bundle/nsis/. Chạy thử nhanh: cargo tauri dev
