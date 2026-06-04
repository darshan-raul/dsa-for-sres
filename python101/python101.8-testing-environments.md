# Python 101.8: Testing and Development Environments

Before writing production code, you need a solid development environment and the ability to verify that your code works correctly. This chapter covers virtual environments, package management, automated testing with pytest, and the infrastructure patterns you'll encounter in DevOps and CI/CD pipelines.

---

## 1. Virtual Environments with `venv`

Python applications depend on packages from PyPI. Installing packages system-wide works for a single project, but breaks down when you work on multiple projects that need different (potentially conflicting) versions of the same package. The solution is **virtual environments** — isolated Python installations with their own site-packages directory.

### Creating a Virtual Environment

```bash
python3 -m venv venv
```

This creates a directory named `venv/` containing:

- `bin/` (or `Scripts/` on Windows) — Python executable and activation scripts
- `lib/python3.x/site-packages/` — installed packages for this environment
- `pyvenv.cfg` — configuration file

Naming convention: the directory is typically called `venv` or `.venv`. Some teams use `.venv` to hide it from casual listing (since dotfiles are hidden by convention).

### Activating the Environment

**Linux/macOS:**
```bash
source venv/bin/activate
```

**Windows (CMD):**
```cmd
venv\Scripts\activate.bat
```

**Windows (PowerShell):**
```powershell
venv\Scripts\Activate.ps1
```

After activation, your shell prompt changes to show the environment name:

```
(venv) $ 
```

The key change is that `python` now points to the venv's Python, and `pip` installs into the venv's site-packages, not the system site-packages.

### Installing Packages

```bash
pip install pytest
pip install requests==2.31.0
pip install -r requirements.txt
```

### Deactivating

```bash
deactivate
```

This restores your original shell PATH. The venv directory itself is untouched — you can reactivate it later.

### Why `python3 -m venv` and Not `pyvenv`?

`python3 -m venv` is the recommended invocation. `pyvenv` was a separate script in older Python versions but is now just a module dispatch to `venv`. Using `-m` ensures you're calling the venv module through the current Python interpreter, which avoids PATH confusion.

### The Problem Without Virtual Environments

Consider two projects:

- Project A needs `requests==2.31.0`
- Project B needs `requests>=3.0.0`

If you install both system-wide, one version overwrites the other. One project breaks. With venv, each project has its own isolated installation. You can also replicate exact environments with `pip freeze` (covered next).

---

## 2. Requirements Files: `pip freeze` and `requirements.txt`

A requirements file lists packages and their exact versions. It's the standard way to share a project's dependencies.

### Creating a Requirements File

```bash
pip freeze > requirements.txt
```

Output looks like:

```
certifi==2024.7.4
charset-normalizer==3.3.2
idna==3.7
requests==2.31.0
urllib3==2.2.2
```

Each line is `package==version`. This is deterministic — anyone installing from this file gets identical versions.

### Installing from a Requirements File

```bash
pip install -r requirements.txt
```

### Requirements File Format Variants

**Exact pins (`package==version`):**
```
pytest==8.2.0
requests==2.31.0
```
Reproducible builds. Preferred for production.

**Minimum versions (`package>=version`):**
```
pytest>=8.0.0
requests>=2.31.0
```
Allows newer versions. Useful for dev where you want latest features, but riskier for production.

**Flexible pins:**
```
requests~=2.31.0
```
This is PEP 440 "compatible release" — means >=2.31.0 and <2.32.0. Allows patches but not minor upgrades.

**No pins (loose):**
```
pytest
requests
```
Pip installs latest available. Dangerous — your colleague might get a different version than you did.

### Managing Multiple Requirement Files

Larger projects often split requirements:

```
requirements.txt       # Core production dependencies
requirements-dev.txt   # Development-only (pytest, black, mypy)
requirements-test.txt  # Testing dependencies
requirements.txt
```

Install all of them as needed. Use `-r` to include one from another:

```
# requirements-dev.txt
-r requirements.txt
pytest>=8.0
black>=24.0
mypy>=1.10
```

### `pip list` — Show Installed Packages

```bash
$ pip list
Package         Version
--------------- -------
certifi         2024.7.4
charset-normalizer 3.3.2
idna            3.7
pip             24.1.2
pytest          8.2.0
requests        2.31.0
setuptools      70.3.0
urllib3         2.2.2
```

### `pip show` — Inspect a Single Package

```bash
$ pip show pytest
Name: pytest
Version: 8.2.0
Summary: pytest: simple powerful testing with Python
Home-page: https://pytest.org/
Author: Holger Krekel
Author-email: holger@krekel.dev
License: MIT
Location: /home/darshan/projects/dsaprep/venv/lib/python3.12/site-packages
Requires: iniconf, packaging, pluggy
Required-by: pytest-cov
```

This shows version, dependencies, and where it's installed. Useful when debugging "which version am I actually using?".

---

## 3. `__pycache__` and `.pyc` Files

When Python imports a module, it compiles the `.py` source to bytecode and caches it in `__pycache__/` directories. This speeds up subsequent imports — Python doesn't need to recompile source that hasn't changed.

### Structure

For a module `mymodule.py`, Python creates:

```
mymodule.py
mymodule/__init__.py
mymodule/__pycache__/
    __init__.cpython-312.pyc   # compiled bytecode
    other.cpython-312.pyc      # for mymodule/other.py
```

The filename format is `<module>.<implementation><version>.pyc`. `cpython-312` means compiled by CPython 3.12. Other implementations (PyPy, Jython) would have different tags.

### The `.pyc` File Contains

- Magic number identifying the bytecode format (version-specific)
- Source modification timestamp (used for invalidation)
- Compiled bytecode (opcodes for the Python virtual machine)

### Why They Exist

1. **Speed**: Importing a cached `.pyc` is ~10x faster than parsing and compiling `.py` each time
2. **Portability**: Bytecode is platform-independent (within Python version)
3. **Persistence**: The cache survives restarts, unlike in-memory compilation

### In Source Control?

Generally, `__pycache__/` directories should NOT be committed:

```
# .gitignore
__pycache__/
*.pyc
*.pyo
*.pyd
```

Bytecode files are regenerated automatically. Committing them creates noise (different timestamps, architecture differences in the binary). Some teams also exclude `.pytest_cache` and `venv/` directories for the same reason.

### Manual Control

```bash
# Compile all .py files to .pyc (rarely needed)
python -m compileall .

# Clear all __pycache__
find . -type d -name __pycache__ -exec rm -rf {} +
```

### The `py_compile` Module

```python
import py_compile
py_compile.compile('mymodule.py')  # generates .pyc immediately
```

---

## 4. The `__name__ == '__main__'` Guard

Python modules can be **run as scripts** or **imported as modules**. The `__name__` variable tells you which context is active.

### How It Works

When Python loads a module, it sets `__name__`:
- If the module is the **main entry point** (run directly), `__name__ == '__main__'`
- If the module is **imported**, `__name__` is the module's dotted name

```python
# greet.py
def greet(name):
    return f"Hello, {name}!"

if __name__ == '__main__':
    # This runs only when greet.py is executed directly
    print(greet("World"))
```

Running it:

```
$ python greet.py
Hello, World!
```

Importing it (in another file or REPL):

```python
>>> import greet
>>> greet.greet("Alice")
'Hello, Alice!'
```

The `if __name__ == '__main__':` block is **skipped** on import.

### Why This Pattern Exists

1. **Module as both library and script**: The same file can be imported by other code or run standalone
2. **Testability**: Tests can import the module without triggering top-level side effects
3. **CLI tool pattern**: Common in scripts that also have reusable functions

### Example: A Module with a CLI Interface

```python
# data_processor.py
import json

def process(data):
    """Core logic usable by other modules."""
    return [item for item in data if item.get('active', False)]

def main():  # CLI entry point
    """Run as: python data_processor.py input.json"""
    import sys
    with open(sys.argv[1]) as f:
        data = json.load(f)
    result = process(data)
    print(json.dumps(result, indent=2))

if __name__ == '__main__':
    main()
```

### Running Modules Directly

```bash
python -m mypackage   # runs mypackage/__main__.py
python -m mypackage.mymodule  # runs mypackage/mymodule.py
```

The `-m` flag finds `__main__.py` in the package directory.

### Common Mistake: Top-Level Side Effects

```python
# BAD example
import requests
response = requests.get('https://api.example.com/data')  # runs on import!

# GOOD pattern
def fetch_data():
    response = requests.get('https://api.example.com/data')
    return response

if __name__ == '__main__':
    data = fetch_data()
    print(data)
```

Always guard network calls, file I/O, and other side effects behind the `__name__` guard.

---

## 5. pytest: The Standard Testing Framework

### Why pytest?

- **Simple API**: Assertions are just Python `assert` statements, not specialized methods
- **Powerful fixtures**: Dependency injection for test setup/teardown
- **Rich features**: Parametrization, markers, coverage plugins
- **Readability**: Tests are plain Python functions, not class hierarchies
- **Industry standard**: Used by Spotify, Dropbox, Chrome, and most Python projects

### Comparison: unittest vs pytest

**unittest** (stdlib, older):

```python
import unittest

class TestMath(unittest.TestCase):
    def test_addition(self):
        self.assertEqual(2 + 2, 4)
```

**pytest** (third-party, modern standard):

```python
def test_addition():
    assert 2 + 2 == 4
```

pytest uses plain assertions, auto-discovery, and fixtures. unittest requires inheriting from `TestCase`, using `self.assert*` methods, and rigid naming conventions. For new projects, pytest is the clear choice. You may encounter unittest in legacy codebases.

### Installation

```bash
pip install pytest
```

---

## 6. Test Discovery

pytest automatically discovers tests by filename patterns:

| Pattern | Description |
|---------|-------------|
| `test_*.py` | Files starting with `test_` |
| `*_test.py` | Files ending with `_test.py` |
| `**/test_*.py` | Recursive search in subdirectories |
| `**/*_test.py` | Recursive search, ends with `_test.py` |

Classes named `Test*` and functions named `test_*` within these files are collected.

### Discovery Example

```
project/
├── tests/
│   ├── __init__.py
│   ├── test_math.py
│   ├── test_strings.py
│   └── integration/
│       ├── __init__.py
│       └── test_api.py
```

Running `pytest` (no arguments) from `project/` recursively finds all matching files.

### Running pytest

```bash
pytest                  # discover and run all tests
pytest -v               # verbose: show each test name and result
pytest -s               # show captured output (print statements)
pytest -k "test_add"    # run only tests with "test_add" in name
pytest -x               # stop on first failure
pytest tests/test_math.py  # run specific file
pytest tests/ -v        # run directory with verbose
```

### Verbose Mode (`-v`)

```
$ pytest -v
tests/test_math.py::test_addition PASSED                          [ 20%]
tests/test_math.py::test_division PASSED                          [ 40%]
tests/test_math.py::test_negative_numbers PASSED                  [ 60%]
tests/test_strings.py::test_uppercase PASSED                      [ 80%]
tests/test_strings.py::test_lowercase PASSED                      [100%]
```

Without `-v`, you get just the summary: `5 passed`.

---

## 7. Assertions

pytest uses standard Python `assert` statements with rich error reporting.

### Basic Assertions

```python
def test_addition():
    assert 2 + 2 == 4

def test_string():
    assert "hello".upper() == "HELLO"

def test_list():
    nums = [1, 2, 3]
    assert nums[0] == 1
    assert len(nums) == 3
    assert 2 in nums

def test_dict():
    config = {'port': 8080, 'debug': True}
    assert config['port'] == 8080
    assert 'debug' in config
```

### Assertion Equality and Differences

```python
def test_list_equality():
    assert [1, 2, 3] == [1, 2, 3]        # pass
    # assert [1, 2, 3] == [1, 3, 2]    # fails: order matters

def test_dict_equality():
    assert {'a': 1, 'b': 2} == {'b': 2, 'a': 1}  # dict order doesn't matter

def test_float_equality():
    assert 0.1 + 0.2 == pytest.approx(0.3)  # floating point comparison
```

### Checking Exceptions with `pytest.raises`

```python
import pytest

def test_division_by_zero():
    with pytest.raises(ZeroDivisionError):
        1 / 0

def test_invalid_cast():
    with pytest.raises(ValueError, match="invalid literal"):
        int("not a number")

def test_custom_exception():
    with pytest.raises(MyError, match="expected pattern"):
        raise MyError("expected pattern text")
```

The `match` argument checks that the exception message matches the regex (substring match by default).

### Boolean and None Checks

```python
def test_truthiness():
    assert True
    assert "non-empty string"
    assert [1, 2]  # non-empty is truthy
    assert not None
    assert not False

def test_none_check():
    result = some_function()
    assert result is None  # identity check for None
    # assert result == None  # works but 'is None' is preferred
```

### Composing Assertions

```python
def test_user_validation():
    user = {'name': 'Alice', 'age': 30, 'active': True}
    assert user['active']
    assert len(user['name']) > 0
    assert user['age'] >= 18
```

---

## 8. Fixtures

Fixtures provide setup and teardown for tests. They replace unittest's `setUp`/`tearDown` with a more flexible dependency injection model.

### Basic Fixture

```python
import pytest

@pytest.fixture
def empty_list():
    return []

def test_empty_list(empty_list):
    assert empty_list == []
    assert len(empty_list) == 0
```

The fixture function is called once per test that uses it. The return value is passed as the argument.

### Fixture with Setup and Teardown

```python
@pytest.fixture
def sample_data():
    data = {'users': [], 'count': 0}
    yield data  # test runs here
    # teardown after test completes
    data.clear()

def test_data_starts_empty(sample_data):
    assert sample_data['count'] == 0

def test_data_is_dict(sample_data):
    assert isinstance(sample_data, dict)
```

`yield` divides the fixture into setup (before yield) and teardown (after yield). This is cleaner than `try/finally` for resource cleanup.

### Fixture Scope

| Scope | Description |
|-------|-------------|
| `function` (default) | Run per test function |
| `class` | Run once per test class |
| `module` | Run once per module (`.py` file) |
| `session` | Run once per pytest invocation |

```python
@pytest.fixture(scope='module')
def database_connection():
    """Open DB connection once for all tests in the module."""
    conn = open_database_connection()
    yield conn
    conn.close()  # teardown

@pytest.fixture(scope='session')
def app_config():
    """Load config once for entire test session."""
    return load_config('config.yaml')
```

Module-scoped fixtures are shared across all tests in a file. If one test modifies the fixture's state, other tests see that modification. Keep this in mind — use `function` scope when state changes.

### Autouse Fixtures

```python
@pytest.fixture(autouse=True)
def setup_logging():
    """Automatically run for every test without explicit mention."""
    logging.basicConfig(level=logging.DEBUG)
```

`autouse=True` runs the fixture for every test automatically. Useful for global setup like logging configuration.

### Fixture with Parameters

```python
@pytest.fixture
def user_factory():
    def _make_user(name, age=18):
        return {'name': name, 'age': age}
    return _make_user

def test_user_creation(user_factory):
    alice = user_factory('Alice')
    assert alice['name'] == 'Alice'
    assert alice['age'] == 18

    bob = user_factory('Bob', age=25)
    assert bob['age'] == 25
```

---

## 9. Parametrization: `@pytest.mark.parametrize`

Running the same test with different inputs is a common pattern. Parametrization avoids code duplication.

### Basic Parametrization

```python
import pytest

@pytest.mark.parametrize("x,y,expected", [
    (2, 2, 4),
    (3, 5, 8),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_addition(x, y, expected):
    assert x + y == expected
```

This generates 4 test cases. Running `pytest -v` shows:

```
test_addition[x-y-expected-0] PASSED  [ 25%]
test_addition[x-y-expected-1] PASSED  [ 50%]
test_addition[x-y-expected-2] PASSED  [ 75%]
test_addition[x-y-expected-3] PASSED  [100%]
```

### Multiple Parameters

```python
@pytest.mark.parametrize("a,b", [
    (1, 2),
    (10, 20),
    (100, 200),
])
@pytest.mark.parametrize("operation", ['add', 'subtract', 'multiply'])
def test_operations(a, b, operation):
    if operation == 'add':
        assert a + b == a + b
    elif operation == 'subtract':
        assert a - b == a - b
```

This creates 3 × 3 = 9 test cases (Cartesian product of parameter sets).

### Named Test Cases

```python
@pytest.mark.parametrize("input,expected", [
    pytest.param([1, 2, 3], 6, id="three elements"),
    pytest.param([1], 1, id="single element"),
    pytest.param([], 0, id="empty list"),
])
def test_sum(input, expected):
    assert sum(input) == expected
```

Output:

```
test_sum[three elements] PASSED  [ 33%]
test_sum[single element] PASSED   [ 33%]
test_sum[empty list] PASSED      [ 33%]
```

The `id` makes failures readable: `test_sum[three elements]` vs `test_sum[1]`.

### String Matching in IDs

```python
@pytest.mark.parametrize("value,expected", [
    (5, "positive"),
    (-5, "negative"),
    (0, "zero"),
])
def test_sign(value, expected):
    pass
```

IDs generated automatically: `test_sign[positive]`, `test_sign[negative]`, `test_sign[zero]`.

---

## 10. Markers

Markers label tests for selective execution.

### Built-in Markers

**Skip a test:**
```python
@pytest.mark.skip(reason="not yet implemented")
def test_future_feature():
    pass
```

**Expected failure:**
```python
@pytest.mark.xfail(reason="known bug, fix in progress")
def test_known_bug():
    assert False  # expected to fail
```

**Skip if condition:**
```python
@pytest.mark.skipif(sys.version_info < (3, 10), reason="requires 3.10+")
def test_new_syntax():
    pass
```

### Custom Markers

Define in `pytest.ini` or `pyproject.toml`:

```ini
[pytest]
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

Use custom markers:

```python
@pytest.mark.slow
def test_slow_operation():
    """Takes 30 seconds to run."""
    pass

@pytest.mark.integration
def test_api_endpoints():
    """Tests actual API, requires network."""
    pass
```

Run only integration tests: `pytest -m integration`

Skip slow tests: `pytest -m "not slow"`

### Combining Markers

```python
@pytest.mark.slow
@pytest.mark.integration
def test_full_pipeline():
    """Slow integration test for complete pipeline."""
    pass
```

---

## 11. Coverage with `pytest-cov`

Code coverage measures what percentage of your code is exercised by tests.

### Installation

```bash
pip install pytest-cov
```

### Usage

```bash
pytest --cov=mypackage           # cover module
pytest --cov=mypackage --cov-report=html  # HTML report
pytest --cov=. --cov-report=term-missing  # show missing lines
pytest --cov=mypackage --cov-report=term  # summary
pytest --cov=mypackage -v        # with verbose
```

### Reports

**Terminal summary:**
```
---------- coverage: platform darwin, Python 3.12.4 ----------
Name                Stmts   Miss  Cover
---------------------------------------------
mypackage/__init__      10      2    80%
mypackage/core.py       45      5    89%
mypackage/utils.py      20      0   100%
---------------------------------------------
TOTAL                 75      7    91%
```

**HTML report:**
```bash
pytest --cov=mypackage --cov-report=html
open htmlcov/index.html  # view in browser
```

### Report Formats

| Format | Flag |
|--------|------|
| Terminal | `--cov-report=term` (default with `-v`) |
| HTML | `--cov-report=html` |
| Term-missing | `--cov-report=term-missing` (shows line numbers) |
| XML (Cobertura) | `--cov-report=xml` (for CI tools like Jenkins) |
| LCOV | `--cov-report=lcov` |

### Coverage Thresholds in CI

```bash
pytest --cov=mypackage --cov-fail-under=80
```

Exit code 1 if coverage drops below 80%. Use this in CI pipelines to enforce quality gates.

---

## 12. DevOps Perspective on Testing

### Testing Infrastructure Scripts

Infrastructure-as-code and deployment scripts must be **idempotent** — safe to run multiple times. Testing verifies idempotency:

```python
import subprocess

def test_package_installed():
    """Verify nginx is installed and running."""
    result = subprocess.run(['dpkg', '-l', 'nginx'], capture_output=True)
    assert result.returncode == 0

def test_service_running():
    """Verify nginx service is active."""
    result = subprocess.run(['systemctl', 'is-active', 'nginx'],
                          capture_output=True, text=True)
    assert result.stdout.strip() == 'active'

def test_config_valid():
    """Verify nginx config syntax."""
    result = subprocess.run(['nginx', '-t'],
                          capture_output=True, text=True)
    assert result.returncode == 0
    assert 'syntax is ok' in result.stderr
```

These tests can run in CI before deployment, catching configuration errors before they hit production.

### Testing DSA Implementations

Data structures and algorithms need rigorous testing:

```python
from stack import Stack

def test_stack_push_pop():
    s = Stack()
    s.push(1)
    s.push(2)
    assert s.pop() == 2
    assert s.pop() == 1

def test_stack_empty():
    s = Stack()
    assert s.is_empty() == True
    s.push(5)
    assert s.is_empty() == False

def test_stack_underflow():
    s = Stack()
    with pytest.raises(IndexError):
        s.pop()
```

You test the **contract** of the data structure: push/pop order, emptiness behavior, overflow/underflow handling. This protects against regressions as you refactor.

### CI/CD Test Stage

Typical pipeline:

```
1. Lint (black, flake8, mypy)
2. Unit Tests (pytest)
3. Integration Tests (longer-running, DB/network)
4. Coverage Report (pytest-cov)
5. Build Artifact
6. Deploy to Staging
7. Deploy to Production
```

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m venv venv
          source venv/bin/activate
          pip install -r requirements.txt
          pip install pytest pytest-cov
      - name: Run tests
        run: |
          source venv/bin/activate
          pytest --cov=src --cov-fail-under=80 -v
```

### Test-Driven Development (TDD) for DSA

```python
# Step 1: Write failing tests
def test_binary_search_found():
    arr = [1, 3, 5, 7, 9]
    assert binary_search(arr, 5) == 2  # index of 5

def test_binary_search_not_found():
    arr = [1, 3, 5, 7, 9]
    assert binary_search(arr, 4) == -1

# Step 2: Write minimal implementation
def binary_search(arr, target):
    return -1  # stub

# Step 3: Implement correctly
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

TDD ensures you understand requirements before coding, and the tests serve as a regression suite forever.

---

## 13. Exercises

### Exercise 1: Set Up a Virtual Environment, Install pytest, and Run a Test

**Objective:** Verify the development environment works end-to-end.

1. Create a virtual environment: `python3 -m venv venv`
2. Activate it: `source venv/bin/activate`
3. Install pytest: `pip install pytest`
4. Run `pip list` and `pip show pytest` to confirm installation
5. Create a file `mytest.py`:

```python
# mytest.py
def test_basic():
    assert 1 + 1 == 2

def test_string():
    assert "hello".upper() == "HELLO"
```

6. Run the tests: `pytest mytest.py -v`
7. Deactivate and confirm the venv is no longer active

**Expected output:**
```
mytest.py::test_basic PASSED
mytest.py::test_string PASSED
2 passed in 0.xx s
```

**Cleanup:**
```bash
deactivate
rm -rf venv mytest.py
```

---

### Exercise 2: Write Comprehensive Tests for a Stack Class

**Objective:** Practice fixtures, assertions, and exception testing.

Implement the following in `test_stack.py`:

1. **Create a Stack class** (in `stack.py` or alongside tests):

```python
# stack.py
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)

    def pop(self):
        if not self._items:
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        if not self._items:
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def is_empty(self):
        return len(self._items) == 0

    def size(self):
        return len(self._items)
```

2. **Write tests using fixtures:**

```python
import pytest
from stack import Stack

@pytest.fixture
def empty_stack():
    """Fresh empty stack for each test."""
    return Stack()

@pytest.fixture
def stack_with_items():
    """Stack with three items, ready to test."""
    s = Stack()
    s.push(1)
    s.push(2)
    s.push(3)
    return s

# Test is_empty on empty stack
def test_is_empty_on_empty(empty_stack):
    assert empty_stack.is_empty() == True

# Test is_empty on non-empty stack
def test_is_empty_on_non_empty(stack_with_items):
    assert stack_with_items.is_empty() == False

# Test push
def test_push(empty_stack):
    empty_stack.push(10)
    assert empty_stack.size() == 1
    assert empty_stack.peek() == 10

# Test pop returns last pushed item (LIFO)
def test_pop(stack_with_items):
    assert stack_with_items.pop() == 3
    assert stack_with_items.pop() == 2
    assert stack_with_items.pop() == 1

# Test pop leaves stack smaller
def test_pop_reduces_size(stack_with_items):
    initial = stack_with_items.size()
    stack_with_items.pop()
    assert stack_with_items.size() == initial - 1

# Test peek does not remove
def test_peek_does_not_remove(stack_with_items):
    original_size = stack_with_items.size()
    top = stack_with_items.peek()
    assert top == 3
    assert stack_with_items.size() == original_size

# Test underflow on empty stack
def test_pop_underflow(empty_stack):
    with pytest.raises(IndexError, match="pop from empty stack"):
        empty_stack.pop()

def test_peek_underflow(empty_stack):
    with pytest.raises(IndexError, match="peek from empty stack"):
        empty_stack.peek()

# Test size
def test_size(stack_with_items):
    assert stack_with_items.size() == 3

def test_size_after_push(empty_stack):
    empty_stack.push(5)
    assert empty_stack.size() == 1

# Test multiple operations
def test_push_pop_sequence(empty_stack):
    empty_stack.push(1)
    empty_stack.push(2)
    empty_stack.pop()
    empty_stack.push(3)
    assert empty_stack.pop() == 3
    assert empty_stack.pop() == 1
    assert empty_stack.is_empty() == True
```

3. Run all tests: `pytest test_stack.py -v`

**Extra challenges:**
- Add `@pytest.mark.parametrize` for testing pop on stacks of different sizes
- Create a module-scoped fixture that simulates a real stack with a maximum capacity
- Test that `is_empty` returns `True` after draining the stack

---

### Exercise 3: Parametrize Tests for `binary_search`

**Objective:** Practice `@pytest.mark.parametrize` with multiple input scenarios.

1. **Implement binary search:**

```python
# binary_search.py
def binary_search(arr, target):
    """
    Search for target in sorted array arr.
    Returns index if found, -1 if not found.
    """
    lo, hi = 0, len(arr) - 1

    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1

    return -1
```

2. **Write comprehensive parametrized tests:**

```python
import pytest
from binary_search import binary_search

# Found in the middle
@pytest.mark.parametrize("arr,target,expected", [
    pytest.param([1, 3, 5, 7, 9], 5, 2, id="middle of odd-length"),
    pytest.param([10, 20, 30, 40, 50], 30, 2, id="middle of longer list"),
    pytest.param([2, 4, 6, 8, 10, 12], 6, 2, id="middle of even-length"),
])
def test_found_in_middle(arr, target, expected):
    assert binary_search(arr, target) == expected

# Found at the left end
@pytest.mark.parametrize("arr,target,expected", [
    pytest.param([1, 3, 5, 7, 9], 1, 0, id="leftmost odd-length"),
    pytest.param([10, 20, 30], 10, 0, id="leftmost short list"),
    pytest.param([42], 42, 0, id="single element match"),
])
def test_found_at_left_end(arr, target, expected):
    assert binary_search(arr, target) == expected

# Found at the right end
@pytest.mark.parametrize("arr,target,expected", [
    pytest.param([1, 3, 5, 7, 9], 9, 4, id="rightmost odd-length"),
    pytest.param([10, 20, 30], 30, 2, id="rightmost short list"),
])
def test_found_at_right_end(arr, target, expected):
    assert binary_search(arr, target) == expected

# Not found — target is between elements
@pytest.mark.parametrize("arr,target", [
    pytest.param([1, 3, 5, 7, 9], 4, id="between 3 and 5"),
    pytest.param([10, 20, 30, 40, 50], 25, id="between 20 and 30"),
    pytest.param([1, 2, 3, 4, 5], 6, id="beyond right end"),
    pytest.param([1, 2, 3, 4, 5], 0, id="below left end"),
])
def test_not_found(arr, target):
    assert binary_search(arr, target) == -1

# Edge cases
def test_empty_array():
    assert binary_search([], 1) == -1

@pytest.mark.parametrize("arr,target,expected", [
    pytest.param([42], 42, 0, id="single element found"),
    pytest.param([42], 1, -1, id="single element not found"),
])
def test_single_element(arr, target, expected):
    assert binary_search(arr, target) == expected

# Duplicate values (first occurrence)
def test_duplicate_values():
    arr = [1, 3, 3, 3, 5]
    result = binary_search(arr, 3)
    # binary_search may return any valid index for duplicates
    assert arr[result] == 3
```

3. Run all tests: `pytest test_binary_search.py -v`

4. **Add coverage:**

```bash
pytest test_binary_search.py --cov=binary_search --cov-report=term-missing -v
```

**Extra challenges:**
- Add tests for arrays of different sizes (10, 100, 1000 elements) to verify scaling
- Use a fixture to generate sorted arrays of arbitrary size, then parametrize with sizes
- Compare performance against Python's built-in `bisect` module

---

## Summary

| Concept | Key Command / Pattern |
|---------|----------------------|
| Create venv | `python3 -m venv venv` |
| Activate | `source venv/bin/activate` |
| Deactivate | `deactivate` |
| Freeze deps | `pip freeze > requirements.txt` |
| Install deps | `pip install -r requirements.txt` |
| List packages | `pip list` |
| Inspect package | `pip show pytest` |
| Run all tests | `pytest` |
| Verbose output | `pytest -v` |
| Capture output | `pytest -s` |
| Filter by name | `pytest -k "pattern"` |
| Stop on first failure | `pytest -x` |
| Parametrized test | `@pytest.mark.parametrize("x,y", [...])` |
| Skip test | `@pytest.mark.skip(reason="...")` |
| Expected failure | `@pytest.mark.xfail(reason="...")` |
| Fixture | `@pytest.fixture` with optional `scope` |
| Coverage report | `pytest --cov=package --cov-report=term-missing` |
| `__main__` guard | `if __name__ == '__main__':` |
| Bytecode cache | `__pycache__/` directory, `*.pyc` files |
| unittest vs pytest | unittest is legacy; pytest is modern standard |

Testing is not optional in professional Python development. A well-tested codebase enables confident refactoring, documentation of behavior, and CI/CD pipelines that catch regressions before they reach production. The patterns in this chapter — venv, pytest, fixtures, parametrization — form the foundation you'll build on for every project going forward.