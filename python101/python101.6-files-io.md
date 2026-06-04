# Python 101.6 — File I/O and Context Managers

**Module:** Python 101.6  
**Goal:** Master file operations, context managers, and work with structured file formats (JSON, CSV).  
**Prerequisites:** Python 101.1–101.5 (variables, control flow, functions, data structures, OOP).

---

## Why This Matters for DSA

File I/O is the bridge between "programs that process data in memory" and "systems that handle real workloads":

| Use Case | File Format | DevOps Tooling |
|----------|-------------|----------------|
| Application logs | Text / JSON Lines | `tail -f`, CloudWatch |
| Infrastructure state | JSON / YAML | Terraform, Kubernetes |
| Billing reports | CSV | Cost Explorer exports |
| Large dataset exports | CSV / TSV | S3 CSV exports |

Context managers guarantee cleanup even when exceptions occur — critical for file handles, network connections, and temporary resources.

---

## 1. The `open()` Builtin

### Modes

```python
f = open("file.txt", "r")      # read (default)
f = open("file.txt", "w")      # write (truncates existing)
f = open("file.txt", "a")      # append
f = open("file.txt", "r+")     # read + write (file must exist)
f = open("file.bin", "rb")     # binary read
f = open("file.bin", "wb")     # binary write
```

**Always** pair `open()` with a context manager (`with` statement) — see Section 2.

### Encoding and Newlines

```python
# Explicit UTF-8 encoding (recommended)
with open("config.json", "r", encoding="utf-8") as f:
    data = f.read()

# Handle different line endings (Windows \r\n vs Unix \n)
with open("log.txt", "r", newline="") as f:  # universal newline mode
    for line in f:
        print(line.rstrip("\n"))
```

**Common gotcha:** On Windows, the default encoding is CP1252, not UTF-8. Always specify `encoding="utf-8"` for cross-platform compatibility.

---

## 2. Context Managers — Guaranteed Cleanup

### Why `with` Matters

Without a context manager, a file handle leaked by an exception is a bug:

```python
# BAD — file stays open if exception occurs
f = open("data.txt", "r")
raise RuntimeError("oops")
f.close()  # never reached

# GOOD — guaranteed cleanup
with open("data.txt", "r") as f:
    data = f.read()
# file is closed even if exception is raised
```

### `contextlib.contextmanager` — Your Own Context Managers

```python
from contextlib import contextmanager

@contextmanager
def timer(label: str):
    """Context manager that prints execution time."""
    import time
    start = time.time()
    try:
        yield  # code inside `with` runs here
    finally:
        elapsed = time.time() - start
        print(f"{label}: {elapsed:.3f}s")

# Usage
with timer("Data processing"):
    process_large_dataset()
```

### Real-World Context Manager: Temporary File Processing

```python
from tempfile import TemporaryDirectory
import subprocess

with TemporaryDirectory() as tmpdir:
    output_file = f"{tmpdir}/results.csv"
    # Process runs with temp directory, auto-deleted on exit
    subprocess.run(["aws", "cost-report", "--output", output_file])
    # Results available during context, gone after exit
```

---

## 3. Reading Files

### Method Comparison

```python
# Entire file as one string — fine for small config files
with open("config.json", "r") as f:
    content = f.read()

# One line at a time — explicit
with open("log.txt", "r") as f:
    while True:
        line = f.readline()
        if not line:
            break
        print(line.strip())

# All lines as a list — MEMORY PROBLEM for large files
with open("log.txt", "r") as f:
    lines = f.readlines()  # Loads entire file into memory!

# Iterating line by line — BEST for large files
with open("log.txt", "r") as f:
    for line in f:  # iterator protocol, one line at a time
        process(line)
```

**Memory efficiency:** Iterating (`for line in f`) uses a buffer of ~8KB. Loading a 10GB log file with `.readlines()` would allocate 10GB of RAM. Iterating uses ~8KB regardless of file size.

---

## 4. Writing Files

```python
# Write string
with open("output.txt", "w") as f:
    f.write("line 1\n")
    f.write("line 2\n")

# Write multiple lines
lines = ["line 1\n", "line 2\n", "line 3\n"]
with open("output.txt", "w") as f:
    f.writelines(lines)

# Force write to disk (flush the OS buffer)
with open("output.txt", "w") as f:
    f.write("data")
    f.flush()      # push to OS buffer
    os.fsync(f.fileno())  # force to disk (for critical data)
```

---

## 5. `pathlib.Path` — The Modern Approach

### Core Operations

```python
from pathlib import Path

# Construction
p = Path("/home/user/project")           # absolute
p = Path("configs") / "app" / "db.json"  # using / operator
p = Path(".") / ".." / "data.csv"        # relative paths

# Existence and type checks
Path("/etc/hosts").exists()    # True
Path("/etc/hosts").is_file()   # True
Path("/usr").is_dir()          # True
Path("/usr/bin").is_dir()      # True

# Read and write text
content = Path("config.json").read_text(encoding="utf-8")
Path("output.json").write_text('{"key": "value"}', encoding="utf-8")

# Directory listing
for item in Path("/etc").iterdir():
    print(item.name)

# Recursive glob — find all files matching pattern
for yaml_file in Path(".").rglob("*.yaml"):
    print(yaml_file)
```

### pathlib vs os.path

```python
# Old way (still works)
import os
os.path.exists("/path/to/file")
os.path.join("dir", "subdir", "file")

# New way (pathlib)
from pathlib import Path
Path("/path/to/file").exists()
Path("dir") / "subdir" / "file"
```

---

## 6. JSON — `json.load/dump` and `json.loads/dumps`

### File vs String

```python
import json

# File objects (load/dump — operate on files)
with open("config.json", "r") as f:
    config = json.load(f)   # JSON file → Python dict

with open("output.json", "w") as f:
    json.dump(config, f, indent=2)  # Python dict → JSON file

# Strings (loads/dumps — operate on strings)
json_string = '{"region": "us-east-1", "instances": 3}'
config = json.loads(json_string)  # JSON string → Python dict

config_dict = {"region": "us-east-1", "instances": 3}
json_string = json.dumps(config_dict)  # Python dict → JSON string
```

### Parsing AWS CLI Output

```python
import json
import subprocess

# AWS CLI outputs JSON to stdout
result = subprocess.run(
    ["aws", "ec2", "describe-instances", "--region", "us-east-1"],
    capture_output=True, text=True, check=True
)
data = json.loads(result.stdout)

for reservation in data["Reservations"]:
    for instance in reservation["Instances"]:
        print(f"{instance['InstanceId']}: {instance['InstanceType']}")
```

### Parsing Kubernetes Manifests

```python
import json
import yaml  # pip install pyyaml

# Kubernetes can output JSON or YAML
manifest_str = Path("deployment.json").read_text()
manifest = json.loads(manifest_str)

# Or YAML
manifest_str = Path("deployment.yaml").read_text()
manifest = yaml.safe_load(manifest_str)  # returns dict

print(f"Deploying: {manifest['metadata']['name']}")
```

### JSON Lines (Streaming JSON)

```python
# JSON Lines: one JSON object per line (common for logs)
# {"event": "login", "user": "alice"}
# {"event": "logout", "user": "bob"}

with open("events.jsonl", "r") as f:
    for line in f:
        event = json.loads(line)
        process(event)  # one event at a time, memory efficient
```

---

## 7. CSV — `csv.reader/DictReader` and `csv.writer/DictWriter`

### Reading CSV

```python
import csv

# Row-based reading
with open("billing.csv", "r", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)  # get header row
    for row in reader:
        print(row)  # list of strings

# Dictionary reading (better for named fields)
with open("billing.csv", "r", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["ResourceID"], row["Cost"])  # access by column name
```

### Writing CSV

```python
import csv

# Row-based writing
with open("output.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["Name", "Region", "Status"])  # header
    writer.writerow(["server-1", "us-east-1", "running"])
    writer.writerow(["server-2", "us-west-2", "stopped"])

# Dictionary writing (cleaner for multiple rows)
with open("output.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["Name", "Region", "Status"])
    writer.writeheader()
    writer.writerow({"Name": "server-1", "Region": "us-east-1", "Status": "running"})
```

**Note:** Always use `newline=""` when opening CSV files. Without it, Excel-produced CSVs may have extra line breaks on Windows.

---

## 8. `tempfile` — Temporary Files and Directories

### When to Use

- Processing large data that shouldn't touch persistent storage
- Temporary staging area for downloaded files
- AWS S3 download → process → delete (never written to disk)

### NamedTemporaryFile

```python
import tempfile

# Temporary file that persists on disk (has a name)
with tempfile.NamedTemporaryFile(mode="w", suffix=".csv", delete=False) as f:
    f.write("col1,col2\n")
    f.write("a,b\n")
    temp_path = f.name  # remember the path — file persists after context exit

# Later: process temp_path, then manually delete
import os
os.unlink(temp_path)
```

### TemporaryDirectory

```python
import tempfile
import subprocess

with tempfile.TemporaryDirectory() as tmpdir:
    # Download S3 file to temp directory
    subprocess.run([
        "aws", "s3", "cp",
        "s3://my-bucket/large-export.csv",
        f"{tmpdir}/data.csv"
    ], check=True)
    
    # Process the downloaded file
    with open(f"{tmpdir}/data.csv", "r") as f:
        for line in f:
            process(line)
# Directory and contents auto-deleted on exit
```

---

## 9. Encoding Gotchas

### UTF-8 vs Latin-1 (ISO-8859-1)

```python
# UTF-8: variable width, supports all Unicode (recommended)
# Latin-1: fixed 1 byte per character, only Western European

# Common error when reading binary data as text
with open("data.bin", "r") as f:  # WITHOUT encoding specified
    data = f.read()  # may raise UnicodeDecodeError

# Correct: specify encoding or open in binary mode
with open("data.bin", "rb") as f:  # binary mode
    data = f.read()

# If you MUST read binary as text (e.g., Latin-1 encoded data)
with open("data.bin", "r", encoding="latin-1") as f:
    data = f.read()  # every byte becomes one character
```

### Binary vs Text Mode

```python
# Text mode: returns str, handles encoding/newlines
with open("image.png", "rb") as f:
    data = f.read()  # returns bytes, not str

# Text mode: returns str, decodes bytes using encoding
with open("image.png", "r", encoding="utf-8") as f:  # WRONG for PNG
    data = f.read()  # UnicodeDecodeError on binary file
```

---

## 10. DevOps实战

### Reading System Logs

```python
from pathlib import Path

# Read last 100 lines of syslog (requires root/sudo access typically)
syslog = Path("/var/log/syslog")
if syslog.exists():
    with open(syslog, "r", errors="ignore") as f:  # ignore encoding errors
        lines = f.readlines()[-100:]
        for line in lines:
            print(line.rstrip())
```

### AWS CLI JSON Processing

```python
import json
import subprocess

# Get running EC2 instances with specific tags
result = subprocess.run(
    [
        "aws", "ec2", "describe-instances",
        "--filters", "Name=instance-state-name,Values=running",
        "--query", "Reservations[].Instances[].[InstanceId,InstanceType,Tags[?Key=='Name'].Value[0]]",
        "--output", "json"
    ],
    capture_output=True, text=True, check=True
)
instances = json.loads(result.stdout)
for instance_id, instance_type, name in instances:
    print(f"{name or 'unnamed'}: {instance_id} ({instance_type})")
```

### S3 CSV Export Processing

```python
import csv
import subprocess
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmpdir:
    csv_path = f"{tmpdir}/export.csv"
    
    # Download CSV from S3
    subprocess.run([
        "aws", "s3", "cp",
        "s3://billing-reports/june-2024.csv",
        csv_path
    ], check=True)
    
    # Filter and process without loading entire file
    with open(csv_path, "r", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            if row["Service"] == "EC2" and float(row["Cost"]) > 100:
                print(f"{row['ResourceId']}: ${row['Cost']}")
```

### Kubernetes Manifest Processing

```python
import json
import yaml
from pathlib import Path

# Process all YAML manifests in a directory
for manifest_file in Path("kubernetes/").rglob("*.yaml"):
    with open(manifest_file, "r") as f:
        # Kubernetes YAML may have multiple documents (--- separator)
        for doc in yaml.safe_load_all(f):
            if doc and doc.get("kind") == "Deployment":
                name = doc["metadata"]["name"]
                replicas = doc["spec"]["replicas"]
                print(f"Deployment {name}: {replicas} replicas")
```

---

## Exercises

### Exercise 1: Recursive YAML File Finder

**Goal:** Use `pathlib` to recursively find all YAML files (`.yaml` and `.yml`) in a directory tree.

**Hint:** Use `Path.rglob("*.yaml")` and `Path.rglob("*.yml")`.

```python
from pathlib import Path

def find_yaml_files(root_path: str) -> list[Path]:
    """Find all YAML files recursively under root_path."""
    root = Path(root_path)
    yaml_files = []
    
    # Your code here: iterate over root.rglob() for both .yaml and .yml
    # Add found files to yaml_files list
    
    return yaml_files

# Test
for f in find_yaml_files("/home/darshan/projects/dsaprep"):
    print(f)
```

### Exercise 2: Stream JSON Lines File

**Goal:** Process a large JSON Lines file (one JSON object per line) without loading it all into memory.

```python
import json
from pathlib import Path

def stream_jsonl(file_path: str):
    """Yield one parsed JSON object at a time from a JSONL file."""
    with open(file_path, "r") as f:
        for line in f:
            # Skip empty lines
            line = line.strip()
            if not line:
                continue
            # Parse and yield the JSON object
            yield json.loads(line)

# Usage example
for obj in stream_jsonl("events.jsonl"):
    print(obj.get("event"), obj.get("timestamp"))
```

### Exercise 3: Parse EC2 Instance CSV

**Goal:** Read a CSV of EC2 instances and filter by instance type.

```python
import csv
from pathlib import Path

def filter_ec2_by_type(csv_path: str, instance_type: str) -> list[dict]:
    """Filter EC2 instances by type from a CSV export."""
    results = []
    
    with open(csv_path, "r", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            if row.get("InstanceType") == instance_type:
                results.append(row)
    
    return results

# Example usage
instances = filter_ec2_by_type("ec2-instances.csv", "t3.medium")
for inst in instances:
    print(f"{inst['InstanceId']}: {inst['InstanceType']} in {inst['Region']}")
```

---

## Key Takeaways

1. **Always use `with` for file operations** — guaranteed cleanup, even on exceptions.
2. **Iterate line-by-line for large files** — `for line in f` beats `.readlines()`.
3. **Use `pathlib.Path`** — cleaner API than `os.path` functions.
4. **JSON Lines for streaming** — one JSON object per line handles files too large for `json.load()`.
5. **`csv.DictReader`** — access columns by name, more readable than index.
6. **`tempfile`** — process large data without full memory load or persistent storage.
7. **Specify encoding explicitly** — `encoding="utf-8"` avoids platform-specific surprises.
