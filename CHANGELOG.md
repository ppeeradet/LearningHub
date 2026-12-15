# Changelog

การเปลี่ยนแปลงสำคัญของโปรเจกต์นี้จะบันทึกไว้ในไฟล์นี้

## [Unreleased]

## [1.2.0] - 2026-12-15

### Changed

- ปรับหน้าแรกให้รองรับมือถือและแท็บเล็ต (responsive): ขยายกรอบเป็น 1200px, grid 1/2/4 คอลัมน์ตามขนาดจอ
- ปุ่มแก้ไข/ลบบนการ์ดแสดงตลอดบนจอสัมผัส (เดิมโผล่เฉพาะตอน hover)
- หน้าต่างเพิ่ม/แก้ไขกิจกรรมเลื่อนภายในจอได้ และช่องกรอกเรียงแถวเดียวบนมือถือ
- ปุ่มและช่องกรอกขนาดเหมาะกับนิ้ว (≥44px, input 16px กัน iOS ซูม)
- viewport: เอา `user-scalable=no` ออก, เพิ่ม `viewport-fit=cover` และรองรับ safe-area
- ลดจำนวนดาวเคลื่อนไหวบนจอเล็ก และเคารพ prefers-reduced-motion
- ไม่แตะ logic/ข้อมูล/Firebase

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
