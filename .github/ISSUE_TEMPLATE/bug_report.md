---
name: Bug report
about: Report a bug in plate detection, OCR, FastAPI backend, or web UI
title: "[Bug] "
labels: bug
---

## Mô tả lỗi / Bug Description
Mô tả ngắn gọn vấn đề gặp phải.

## Các bước tái hiện / Steps to Reproduce
1. Khởi chạy bằng lệnh ...
2. Tải ảnh/video/camera ...
3. Kết quả thực tế vs. kết quả mong đợi ...

## Môi trường / Environment
- OS: (Windows / Linux / macOS)
- Python version:
- CPU / GPU (CUDA version nếu có):
- Input type: (Image / Video / Webcam)

## Logs / Ảnh chụp màn hình
`	ext
Dán traceback hoặc log tại đây
`
"@ }
    )

# PR 4: restricted-zone-vehicle-detection
Create-And-Merge-PR -Repo "JunnDung/restricted-zone-vehicle-detection" 
    -Branch "docs/add-contributing-and-issue-template" 
    -Title "docs: add contributing guide and bug report issue template" 
    -Body "Adds CONTRIBUTING.md and a structured bug report template for ZoneGuard (YOLO + ByteTrack)." 
    -Files @(
        @{ Path = "CONTRIBUTING.md"; Message = "docs: add contributing guide"; Content = @"
# Contributing to ZoneGuard

Cảm ơn bạn đã quan tâm và đóng góp cho **ZoneGuard** (Restricted Zone Vehicle Detection)!

## Quy trình đóng góp
1. Fork repository và tạo branch mới (ví dụ: `feat/zone-export` hoặc `fix/tracker-id`).
2. Cài đặt môi trường theo hướng dẫn trong `README.md` (`setup.ps1` hoặc `pip install -r requirements.txt`).
3. Chạy bộ kiểm thử hiện có để đảm bảo CI xanh trước khi tạo PR:
   ```bash
   pytest
   ```
4. Mở Pull Request mô tả rõ thay đổi, file ảnh hưởng (`pipeline.py`, `zones.py`, `classification.py`, `store.py`, `web/`) và kết quả kiểm thử.