# Source QA — ayn-al-hayat (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 27 |
| blocks | 5261 |
| source → extracted chars | 1,411,158 → 1,411,505 (0.0% lost) |
| print page markers | 1126 |
| footnote refs / bodies | 2074 / 2074 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: مشخصات کتاب
- duplicate chapter title x2: فهرست مطالب
- 10 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست مطالب

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
