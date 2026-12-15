# Source QA — masar-al-shia (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 17 |
| blocks | 563 |
| source → extracted chars | 52,172 → 52,185 (0.0% lost) |
| print page markers | 63 |
| footnote refs / bodies | 404 / 198 |

## Blocking (0)

- none

## Warnings (4)

- 7 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 205 footnote reference(s) with no body (first: ch-004: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
