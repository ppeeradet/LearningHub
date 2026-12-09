# Changelog

การเปลี่ยนแปลงสำคัญของโปรเจกต์นี้จะบันทึกไว้ในไฟล์นี้

## [Unreleased]

## [1.1.0] - 2026-12-09

### Added

- เพิ่ม `manifest.webmanifest` ใช้ชื่อ LearningHub สำหรับปักไว้หน้า Home (standalone)
- เพิ่มไอคอนใหม่ใน `icons/` (SVG ต้นแบบ, 180/192/512 PNG, favicon) — หนังสือเปิดตรงกลางเชื่อมหมวดคณิต/วิทย์/ภาษา/เครื่องมือ
- เพิ่ม meta/link ใน `<head>` สำหรับ iOS และ Android

### Changed

- เปลี่ยน `<title>` เป็น LearningHub
- แก้เฉพาะ `<head>` ของ `index.html` ไม่แตะ gameplay

## [1.0.0] - 2026-09-06

### Added

- เพิ่มเอกสารมาตรฐานของ repository: `README.md`, `CHANGELOG.md` และ `version.json`
- ระบุ `index.html` เป็น canonical production file
- บันทึกสถานะไฟล์ HTML legacy จากการเปรียบเทียบ SHA-256
- เพิ่ม `LEGACY_REVIEW.md` พร้อมผลตรวจเชิงโค้ดและข้อเสนอแนะ โดยยังไม่ย้ายหรือลบไฟล์

### Changed

- ไม่มีการเปลี่ยน gameplay หรือ `index.html`
