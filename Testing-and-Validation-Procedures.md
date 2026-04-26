Testing and Validation Workflow

This project uses a local, build-tree-based test runner as the authoritative validation mechanism:

    python development_tools/test_runner.py

This command rebuilds the project and runs the full Python test suite against the build output. It is the standard and required method for validating changes.

Common usage:

    # Standard full test run (required before commit/push)
    python development_tools/test_runner.py

    # Run with large and huge test datasets
    SASMOL_LARGETEST=y SASMOL_HUGETEST=y \
    python development_tools/test_runner.py

    # Run a specific test suite
    python development_tools/test_runner.py --suite calculate

Testing Policy

Before committing or pushing code, developers must:

- Run the full test suite and confirm all tests pass
- Run large/huge test modes when modifying I/O, large data handling, or performance-sensitive code
- Avoid changing numerical behavior unless explicitly intended and reviewed

Design Rationale

We intentionally avoid external continuous integration (CI) systems such as GitHub Actions. While useful in large or highly distributed projects, these systems introduce maintenance overhead and can become a barrier when configurations drift or tools change over time.

This project prioritizes:
- Simplicity and long-term maintainability
- Deterministic, local validation
- Minimal external dependencies
- Preservation of historically validated numerical behavior

The local test runner is therefore the single authoritative validation tool.

CI may be introduced in the future if the project grows to require multi-developer coordination or cross-platform validation, but it is not part of the current workflow.