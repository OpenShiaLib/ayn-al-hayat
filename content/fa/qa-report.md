# Source QA — ayn-al-hayat (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 26 |
| blocks | 9720 |
| source → extracted chars | 1,474,867 → 1,474,893 (-0.002% lost) |
| print page markers | 1126 |
| footnote refs / bodies | 2074 / 2074 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: اشاره
- duplicate chapter title x2: فهرست مطالب
- 12 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست مطالب

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
