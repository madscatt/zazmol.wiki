Here’s the revised GitHub issue comment with your actual usage baked in:

---

We discussed adding CI (e.g. GitHub Actions) to automatically run tests on push, but given the current size and workflow of the project, we are choosing not to introduce external CI at this time.

We already have a dedicated, build-aware test harness with a single canonical entry point:

```bash
python development_tools/test_runner.py
```

This runner:

* Rebuilds the project (`setup.py build`) by default
* Tests against the build tree (`build/lib.*`)
* Supports targeted test suites via `--suite`
* Allows reuse of an existing build via `--no-build`
* Supports large and huge dataset testing via environment variables

Typical usage:

```bash
# Standard full test run (required before commit/push)
python development_tools/test_runner.py

# Run with large and huge test datasets
SASMOL_LARGETEST=y SASMOL_HUGETEST=y \
python development_tools/test_runner.py

# Run a specific test suite
python development_tools/test_runner.py --suite calculate

# List available suites
python development_tools/test_runner.py --list
```

The main concern with CI systems is long-term maintenance and workflow friction. External tooling (e.g. GitHub Actions) tends to drift over time (Python versions, runners, configs), and if not used regularly can become a barrier to working on the code.

For this project—a small, expert-driven scientific codebase with historically validated numerical behavior—this cost outweighs the benefit.

Instead, we are adopting a lightweight, developer-enforced testing policy:

* All tests must pass locally before committing or pushing
* Large/huge test modes should be run when modifying I/O or performance-sensitive code
* Numerical behavior must not change unless explicitly intended and reviewed

We may revisit CI in the future if the contributor base grows or if cross-platform validation becomes necessary, but for now the local test runner remains the authoritative mechanism.
