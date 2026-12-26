# PR #2898 — Windows desktop packaging regression

Tested 2026-12-26 on Windows x64, CPython 3.12.15. Same test, same interpreter, two isolated checkout snapshots:

- Latest upstream `main` at `855d3eeb535fd69f07bb223c2dac695e5e71addf`: **2 failed** (exit 1).
- Published PR head `be6d97c596651a56d5e66b5a1c654977ea32e736`: **2 passed** (exit 0).

## What this proves

The existing PR test [tests/test_msi_paths.py](https://github.com/khalid-techafk/freefall/blob/be6d97c596651a56d5e66b5a1c654977ea32e736/tests/test_msi_paths.py#L21) stages synthetic PE fixtures for both the CLI and desktop binary. On current main the CLI is staged but the desktop binary is missing. On the PR both are staged, including in a checkout with brackets in its path. It mocks cargo and the download operation: nothing is downloaded or installed. This is a packaging/integration regression covering the Windows GUI delivery gap discussed in #63 and #2617, not a benchmark or a proof of complete GUI parity, safety, or live provider support.

## Reproduce

With a Windows development environment and the repository's documented test dependencies installed, in two disposable working directories at the above SHAs copy the exact PR version of `tests/test_msi_paths.py` to `tests/test_pr2898_msi_paths.py` in each (the PR original is unchanged). Use that identical file on both snapshots. Set `PYTHONPATH` to each snapshot's `src`. Leave `FREEFALL_WINDOWS_E2E` unset and run:

```powershell
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
$env:PYTHONDONTWRITEBYTECODE = '1'
python -m pytest -q -p no:cacheprovider --tb=short tests/test_pr2898_msi_paths.py
```

For this experiment only source/tests, pyproject and packaging fixtures were exported using git archive at the exact two SHAs. No working branch was reset, rebased, or changed. Commands ran twice with matching results. Outputs below preserve the actual test stdout with machine-local account paths redacted; the exit code was appended by the recording wrapper.

### Main output

```text
FF                                                                       [100%]
================================== FAILURES ===================================
_________________ test_msi_uses_literal_checkout_paths[plain] _________________
tests\test_pr2898_msi_paths.py:64: in test_msi_uses_literal_checkout_paths
    assert (stage / "bin/freefall-app.exe").read_bytes() == client
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
C:\Users\[redacted]\AppData\Roaming\uv\python\cpython-3.12-windows-x86_64-none\Lib\pathlib.py:1019: in read_bytes
    with self.open(mode='rb') as f:
         ^^^^^^^^^^^^^^^^^^^^
C:\Users\[redacted]\AppData\Roaming\uv\python\cpython-3.12-windows-x86_64-none\Lib\pathlib.py:1013: in open
    return io.open(self, mode, buffering, encoding, errors, newline)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   FileNotFoundError: [Errno 2] No such file or directory: 'C:\Users\[redacted]\\AppData\\Local\\Temp\\pytest-of-[redacted]\\pytest-16\\test_msi_uses_literal_checkout0\\plain\\clients\\windows\\packaging\\out\\stage\\bin\\freefall-app.exe'
---------------------------- Captured stdout call -----------------------------
1/4 client (release)

freefall-windows.exe: the client needs no Visual C++ runtime DLL

2/4 python.org embeddable Python 3.13.17, checked and signed

______________ test_msi_uses_literal_checkout_paths[build[2026]] ______________
tests\test_pr2898_msi_paths.py:64: in test_msi_uses_literal_checkout_paths
    assert (stage / "bin/freefall-app.exe").read_bytes() == client
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
C:\Users\[redacted]\AppData\Roaming\uv\python\cpython-3.12-windows-x86_64-none\Lib\pathlib.py:1019: in read_bytes
    with self.open(mode='rb') as f:
         ^^^^^^^^^^^^^^^^^^^^
C:\Users\[redacted]\AppData\Roaming\uv\python\cpython-3.12-windows-x86_64-none\Lib\pathlib.py:1013: in open
    return io.open(self, mode, buffering, encoding, errors, newline)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   FileNotFoundError: [Errno 2] No such file or directory: 'C:\Users\[redacted]\\AppData\\Local\\Temp\\pytest-of-[redacted]\\pytest-16\\test_msi_uses_literal_checkout1\\build[2026]\\clients\\windows\\packaging\\out\\stage\\bin\\freefall-app.exe'
---------------------------- Captured stdout call -----------------------------
1/4 client (release)

freefall-windows.exe: the client needs no Visual C++ runtime DLL

2/4 python.org embeddable Python 3.13.17, checked and signed

=========================== short test summary info ===========================
FAILED tests/test_pr2898_msi_paths.py::test_msi_uses_literal_checkout_paths[plain]
FAILED tests/test_pr2898_msi_paths.py::test_msi_uses_literal_checkout_paths[build[2026]]
EXIT=1
```

### PR output

```text
..                                                                       [100%]
EXIT=0
```

### Additional check, not a regression claim

The PR's existing `test_on_windows_the_watcher_never_blocks_other_uses_of_stdin` also ran successfully on both current main and PR; this is **not** a before/after improvement on current main. The genuine before/after proof above concerns packaging. Full `make ci`, a fresh rebase, Mac hardware, live screen/capture, real Drive, and hosted provider tests are not established by this evidence. The broad draft should remain a draft pending maintainer guidance on a narrow Windows change.
