# Golden Tests

`uml2semantics` includes a **golden regression test** to ensure that code changes do not silently alter the generated ontology.

---

## Test Layout

- `tests/test_golden.py` – invokes the CLI and writes a new `out.ttl` into a temporary directory.  
- `examples/golden-out.ttl` – golden reference ontology.  

The test asserts that the CLI output exactly matches this golden file (modulo trailing whitespace).

---

## Running Tests

From the project root:

```bash
pytest
```

If the implementation or example TSVs change in a controlled way, you can:

1. Re-run the CLI manually to regenerate the ontology.  
2. Inspect and validate the differences.  
3. Replace `examples/golden-out.ttl` with the new ontology.  
4. Commit both code and golden file change together.

This pattern gives you a lightweight but effective guard against accidental semantic drift.
