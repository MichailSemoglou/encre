# Contributing to Encre

Thank you for your interest in contributing to Encre. This document explains
how to report problems, propose changes, and work within the conventions
established for this project.

## Table of contents

- [Reporting issues](#reporting-issues)
- [Proposing lesson changes](#proposing-lesson-changes)
- [Coding conventions](#coding-conventions)
- [Running sketches locally](#running-sketches-locally)
- [Maintaining dual-track parity](#maintaining-dual-track-parity)
- [Commit messages and pull requests](#commit-messages-and-pull-requests)

---

## Reporting issues

Open an issue on GitHub using the appropriate template:

- **Bug report** for errors in code, incorrect output, or broken imports.
- **Lesson feedback** for pedagogical concerns, unclear instructions, or
  suggestions about learning objectives.

Before opening an issue, search existing issues to avoid duplicates. Include
the Python version, Processing version (if applicable), and operating system
in all bug reports.

---

## Proposing lesson changes

Encre follows a fixed 17-lesson sequence with a 6-day advanced workshop.
The sequence, lesson numbering, and filenames are stable and will not change
without a documented pedagogical reason.

Acceptable proposals:

- Correcting factual errors or outdated API calls.
- Improving clarity of comments, docstrings, or inline explanations.
- Fixing broken references or dead links.
- Adding or correcting canonical references in lesson headers.
- Improving parity between `.pyde` and `_py5.py` files.

Proposals out of scope for a standard PR:

- Adding new lessons or renumbering existing ones.
- Replacing the creative content (the artistic conceit of a lesson).
- Adding dependencies not already in `requirements.txt`.

If you want to propose something outside scope, open an issue first to
discuss the rationale before writing code.

---

## Coding conventions

### py5 files (`_py5.py`)

- Python 3.10 or later syntax.
- Line length: 100 characters (enforced by `ruff` and `black`).
- `ruff` rules in effect: `E`, `F`, `W`, `I`, `B`, `UP`.
- Naming follows py5 conventions: `setup()`, `draw()`, `mouse_pressed()`,
  `key_pressed()` (snake_case, no `def setup(this):` pattern).
- Every `_py5.py` file must guard the `run_sketch()` call:

  ```python
  if __name__ == "__main__":
      py5.run_sketch()
  ```

  This guard is required so the import tests can load the module without
  launching a display window.

- Use British spelling in all comments and docstrings (colour, behaviour,
  analyse, organise, recognise, centre).
- No em dashes. Use commas, semicolons, colons, or full stops.
- No contractions in prose comments (write "do not", not "don't").
- No emoji.

### Processing Python Mode files (`.pyde`)

- Processing's Python Mode runs a restricted dialect of Python 2-compatible
  Jython. Do not use f-strings, type annotations, walrus operators, or other
  Python 3-only syntax in `.pyde` files.
- Do not run formatters (`black`, `ruff`) against `.pyde` files; the
  formatter output may produce syntax that Jython cannot parse.
- Keep `.pyde` and `_py5.py` files conceptually in sync: same palette
  definitions, same colour tuples, same algorithm structure.

### `utils/` directory

- Same conventions as `_py5.py` files.
- Utility functions must be importable without side effects.

### Markdown and documentation

- British spelling throughout.
- No em dashes, no italics in prose, no curly quotation marks.
- No superlatives or marketing language.
- Tabular numerals for dates (`2026-04-24`) and versions (`1.1.0`).

---

## Running sketches locally

### py5 version (`_py5.py`)

1. Clone the repository:

   ```
   git clone https://github.com/MichailSemoglou/encre.git
   cd encre
   ```

2. Create a virtual environment and install dependencies:

   ```
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Run any lesson sketch:

   ```
   python lessons/01_hello_processing/hello_processing_py5.py
   ```

   py5 requires a display (X11 or macOS window server). It cannot run in a
   headless terminal without a virtual framebuffer.

### Processing Python Mode version (`.pyde`)

1. Download [Processing 4.x](https://processing.org/download).
2. Install Python Mode: in Processing, click the mode selector (top right,
   labelled "Java"), choose "Add Mode...", and install "Python Mode for
   Processing 4".
3. Open a `.pyde` file from the `lessons/` directory using
   File > Open in Processing.
4. Press the Run button or use Ctrl+R / Cmd+R.

### Advanced workshop prerequisites

Some workshop days have additional dependencies:

| Day | Extra dependency                             |
|-----|----------------------------------------------|
| 1   | `opencv-python`                              |
| 3   | `tensorflow` or `torch` (optional, see note) |
| 4   | `mediapipe` (Python 3.9 to 3.11 only), requires network on first run to download `hand_landmarker.task` |
| 6   | `pymunk`                                     |

Install all optional dependencies at once:

```
pip install -r advanced_workshop/requirements.txt
```

---

## Maintaining dual-track parity

Every lesson ships in two forms:

| File pattern           | Runtime                         |
|------------------------|---------------------------------|
| `NN_name.pyde`         | Processing 4.x with Python Mode |
| `NN_name_py5.py`       | Standalone py5 (Python 3.10+)   |

The parity test (`tests/test_parity.py`) verifies that both files exist for
each lesson, both define `setup` and `draw`, and that any palette colour
tuples are identical. Run it before opening a PR:

```
python -m pytest tests/test_parity.py -v
```

When editing lesson code, update both files. The two files may differ in:

- Import statements (py5 uses `import py5`; `.pyde` uses none).
- The `run_sketch()` guard (py5 only).
- Minor API differences: `py5.run_sketch()` vs implicit Processing loop,
  `py5.color()` vs `color()`.

Do not diverge the underlying algorithm or palette between the two files.

---

## Commit messages and pull requests

- Write commit messages in the imperative mood:
  "Fix palette tuple mismatch in lesson 07", not "Fixed" or "Fixing".
- Reference issue numbers where applicable: `Closes #12`.
- One pull request per logical change. Do not combine unrelated fixes.
- PR titles should identify the lesson or component: "Lesson 05: fix
  noise seed not reset on keypress".
- Include in the PR body: what changed, why, and which lessons or tests
  are affected.

---

## Questions

For questions not covered here, open a discussion on GitHub or email
m.semoglou@tongji.edu.cn.
