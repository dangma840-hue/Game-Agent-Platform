# ADR-0001: Product Boundaries

- Status: Accepted
- Date: 2026-12-27

## Context
Cần xác định ranh giới sản phẩm để tránh trộn với dự án Jarvis.

## Decision
Game Agent Platform là ứng dụng Windows độc lập, repository và lifecycle riêng. Kiến trúc gồm Shared Platform Core và các Game-specific Agents/Adapters. Hỗ trợ single-agent và multi-agent modes.

## Consequences
- Không có dependency Jarvis.
- Core phải ổn định và game-agnostic.
- Mỗi Agent có package, config, tests và version riêng.
- Multi-agent chỉ bật khi tài nguyên và session isolation được xác nhận.
