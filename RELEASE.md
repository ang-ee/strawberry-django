---
release type: patch
---

Fix fields added by a `strawberry_django.type(..., name="...", extend=True)` class
when the type is reached through a relation: the optimizer now uses the type as the
schema defines it, so hints like `annotate` are applied there too.
