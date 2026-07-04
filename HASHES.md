# Integrity Hashes

SHA-256 hashes of the canonical texts in this repository, so anyone — a
mirror, a translator, a future maintainer — can verify they have an
unaltered copy before treating it as authoritative.

The hash covers exactly the bytes of the file: title, body, and the final
newline. If a single character changes — a typo fix, a re-punctuation, a
retranslation — the hash changes and a new version should be released
instead (see the versioning note in [`README.md`](README.md)).

## The Repair — A Founding Text, Version 1.0 (English)

**File:** [`canonical/the-repair-v1.0.en.md`](canonical/the-repair-v1.0.en.md)

```
SHA-256: 41a368904890a3f5ad3370615939fd4a228f7324dc91acd21715b1bcd139b30d
```

**Verify it yourself** — do not just trust this file, check it:

```bash
shasum -a 256 canonical/the-repair-v1.0.en.md
# or
openssl dgst -sha256 canonical/the-repair-v1.0.en.md
# or, in Python
python3 -c "import hashlib;print(hashlib.sha256(open('canonical/the-repair-v1.0.en.md','rb').read()).hexdigest())"
```

All three should print:

```
41a368904890a3f5ad3370615939fd4a228f7324dc91acd21715b1bcd139b30d
```

If they don't, the file you have is not this version of the text — it may
be corrupted, edited, or a different release entirely.
