# ADR-0002: Hybrid Game Control

- Status: Accepted as product direction; implementation subject to P0 validation
- Date: 2026-12-27

## Decision
Ưu tiên adapter/API/UI integration chính thức nếu có và được phép. Nếu không, dùng screen capture + computer vision + input automation thông thường, có giới hạn và xác minh sau hành động.

## Constraints
- Không giả định API công khai tồn tại.
- Không bypass anti-cheat, DRM, CAPTCHA hoặc access control.
- State confidence thấp hoặc unknown → không gửi input.
- Mọi controller có timeout, rate limit, pause và emergency stop.
