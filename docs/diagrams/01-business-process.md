# 01 — Business process (As-Is / To-Be)

content-history-archive-web (Archive Ribbon, history.bookchaowalit.com) คือ timeline แบบป้ายพิพิธภัณฑ์ที่ใช้ข้อมูลสังเคราะห์ 4 รายการที่ฝังในโค้ด ให้ผู้อ่านเปิดแต่ละยุคจากรายการในหน้าแรกเพื่อดูวัตถุ ป้ายอธิบาย และคำถาม เป็นงานศึกษาด้านบรรณาธิการ ไม่ใช่แหล่งอ้างอิงทางวิชาการ ไม่มี API บัญชี หรือที่เก็บข้อมูล

Last reviewed: 2026-11-28 · commit `c343f8d`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  AUTHOR["owner/AI แก้ lib/archive.ts (eras 4 รายการ)"] --> PUSH["push / PR เข้า main"]
  PUSH --> CI["CI: lint, typecheck, tests, build, security scan (ตรวจอย่างเดียว ไม่ gate deploy)"]
  PUSH -.->|"push main: Vercel Git integration ตาม PRODUCT.md (ไม่รอ CI; ติด quota 100/วัน ครั้งล่าสุด) [ต้องยืนยัน]"| DEPLOY["Vercel production: generateStaticParams จาก eras"]
  READER["ผู้อ่าน"] --> HOME["/ (ThreadView server-rendered): รายการ era เรียงเก่าก่อน"]
  DEPLOY --> HOME
  HOME -->|"คลิกรายการ"| ENTRY["/entries/id (server-rendered)"]
  ENTRY --> KNOWN{"id อยู่ใน eras?"}
  KNOWN -->|no| NF["404 (dynamicParams = false)"]
  KNOWN -->|yes| VIEW["EraView: ป้าย + ลิงก์ก่อนหน้า/ถัดไป + SYNTHETIC RECORD"]
  APP["ทั้งแอป (instrumentation.ts + instrumentation-client.ts)"] -->|error| SENTRY["Sentry (ถ้ามี DSN; beforeSend ลบ request/user/breadcrumbs/extra, เก็บเฉพาะ contexts ของแพลตฟอร์ม, ตัด ?query/#hash ในข้อความ/ชื่อไฟล์/transaction)"]
```

Sources: `lib/archive.ts`, `app/page.tsx`, `app/entries/[id]/page.tsx`, `components/archive-views.tsx`, `lib/sentry.ts`, `instrumentation.ts`, `instrumentation-client.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

หมายเหตุ: `PRODUCT.md` (2026-10-23) บันทึกว่า deploy ของ commit L2 ถูกชะลอเพราะ quota Vercel; production ตอนนี้รัน commit ไหน [ต้องยืนยัน]

## To-Be

ไม่มี To-Be ที่เขียนไว้ (`PRODUCT.md` กำหนดขอบเขตว่าเป็นข้อมูลสังเคราะห์และไม่ต้องมี API/ข้อมูลจริง)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของกระบวนการ → owner กำหนดว่าคงเป็น demo ข้อมูลสังเคราะห์หรือจะเพิ่มข้อมูล/แหล่งอ้างอิงจริง | decide | owner | ไม่มีใน `PRODUCT.md` / `specs/` |

## Open questions

- Production รัน commit ล่าสุดของ main แล้วหรือยัง (deploy ถูกบล็อกด้วย quota เมื่อ 2026-10-23)
