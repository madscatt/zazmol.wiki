# ----------------------------------------------------------------------
# SASMOL: Retained Code Rules (Pruned from SASSIE)
# ----------------------------------------------------------------------

0. Indentation

Use consistent indentation across the code base.

Vim-style reference settings:
    set ts=4
    set shiftwidth=4
    set expandtab

Wingware / Emacs:
    Tab Size: 4
    Indent Size: 4
    Indent Style: Spaces Only

gedit:
    Tab width = 4
    Insert spaces instead of tabs
    Enable automatic indentation

Rules:
    - Use 4 spaces for indentation.
    - Do not use tabs.
    - Do not mix tabs and spaces.
    - New code must follow these rules.
    - Existing code may be cleaned up separately.

# ----------------------------------------------------------------------

1. Debugging Flags

For debugging, allow optional DEBUG behavior controlled by config:

    if config.__logging_level__ == "DEBUG":
        DEBUG = True

Usage:

    if DEBUG:
        some_debug_action()

Rules:
    - DEBUG-only code must not run in normal execution.
    - Debug behavior must not affect numerical results.

# ----------------------------------------------------------------------

2. Abbreviations of Class Objects

At the top of methods, assign frequently used attributes to local
variables for readability.

Example:

    def method(self):

        log = self.log
        vars = self.vars
        mol = self.molecule

Usage:

    log.info('processing '+str(vars.n))

Rules:
    - Use short local aliases for readability.
    - Avoid repeated long attribute chains (self.x.y.z).

# ----------------------------------------------------------------------

3. Self Method Usage

When passing objects between modules, pass explicitly rather than using
bound method calls.

Preferred:

    call_some_other_method(self)

    def call_some_other_method(other_self):

Not preferred:

    self.call_some_other_method()

Rules:
    - Avoid implying methods belong to a class when they do not.
    - Make object passing explicit.

# ----------------------------------------------------------------------

4. Print Statements

Do not use print() in code.

Rules:
    - Use logging or DEBUG-controlled output if needed.
    - No required stdout output in normal execution.

# ----------------------------------------------------------------------

5. Comments

Use comments where needed, but sparingly.

Rules:
    - Use '#' for comments.
    - Avoid excessive or redundant comments.

# ----------------------------------------------------------------------

6. Documentation

All methods and classes must include docstrings.

Rules:
    - Follow basic PEP 257 style.
    - Describe inputs, outputs, and behavior.
    - Include limitations where relevant.

# ----------------------------------------------------------------------

7. File I/O

Use OS-independent file handling.

Rule:
    - Use os.path.join() for file paths.

# ----------------------------------------------------------------------