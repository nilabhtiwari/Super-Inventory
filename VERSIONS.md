# Version History & Releases

This file tracks all milestones and releases. Every release is tagged in Git (e.g. 1.0.0, 1.0.1), allowing instant rollback to any exact previous state at any time.

---

### How to Rollback to Any Version
To inspect or restore any version:
- **View all versions**: git tag -l
- **Inspect a version**: git checkout <version-tag>
- **Revert to a version**: git reset --hard <version-tag> && git push origin main --force

---

### Releases

#### [v1.0.0] - 2026-11-30
- **Baseline Release**:
  - Modal improvements (removed / Size, default qty = 1, Pieces default unit, bright stock text, suppressed mobile on-screen keyboard).
  - Create bill barcode scanner kept sticky and continuous scanning enabled on 'product not found' alert.
  - Top app bar vertical size reduced by 15%.
  - Scanner container vertical size reduced by 20% to 137px.
  - Baseline Git tag established.
