# Source QA — ayn-al-hayat (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 27 |
| blocks | 5290 |
| source → extracted chars | 1,473,773 → 1,474,683 (0.0% lost) |
| print page markers | 1126 |
| footnote refs / bodies | 2074 / 2073 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x2: مشخصات کتاب
- duplicate chapter title x2: فهرست مطالب
- 1 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست مطالب
- 1 footnote reference(s) with no body (first: ch-023: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
