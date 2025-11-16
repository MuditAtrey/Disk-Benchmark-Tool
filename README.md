# disk benchmark

tests your disk read/write speeds.

## usage

```bash
python3 disk_benchmark.py
```

options:
- `--size` - file size in MB (default: 100)
- `--files` - number of files (default: 5)
- `--dir` - test directory (default: current)

example:
```bash
python3 disk_benchmark.py --size 500 --files 10
```

## what it does

runs 4 tests:
- sequential write
- sequential read
- random write (4KB blocks)
- random read (4KB blocks)

creates temp files, tests them, cleans up after.

## results

internal drive:

![internal drive test](internal%20drive%20test.png)

external drive:

![external boot drive test](external%20boot%20drive%20test.png)

---

mudit
