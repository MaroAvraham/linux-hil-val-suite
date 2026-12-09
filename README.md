# Linux HIL Validation Suite

[![Linux HIL Validation CI](https://github.com/MaroAvraham/linux-hil-val-suite/actions/workflows/ci_validation.yml/badge.svg)](https://github.com/MaroAvraham/linux-hil-val-suite/actions/workflows/ci_validation.yml)
![Language](https://img.shields.io/badge/Language-C11%20%7C%20Python%203.10-blue.svg)
![Platform](https://img.shields.io/badge/Target-Linux%20Kernel%20x86__64-orange.svg)
![Virtualization](https://img.shields.io/badge/Emulation-Headless%20QEMU%20%7C%20Docker-2496ED.svg)
![Testing](https://img.shields.io/badge/Framework-pytest%20%7C%20pexpect-green.svg)

An end-to-end automated Linux Kernel, Character Driver (LKM), and System Integration validation framework running inside headless QEMU and Docker. Designed to verify `ioctl`/`sysfs` kernel boundaries, block storage integrity, concurrency locking, and `SIGKILL` fault recovery with zero host-OS dependencies.

---

## Architecture

```mermaid
flowchart LR
    CI["GitHub Actions / Makefile"] --> Docker["Docker Container (ubuntu:22.04)"]

    subgraph Docker_Env ["Docker Host Environment"]
        Pytest["pytest + Markers"] --> Harness["QemuController (pexpect)"]
        Pytest -- "on failure" --> Triage["Automated Triage Collector"]
    end

    Harness -- "ttyS0 Serial" --> QEMU["QEMU x86_64 + Block Device"]

    subgraph QEMU_DUT ["Target DUT (Linux Kernel)"]
        Daemon["monitor_cli (C Daemon)"] -- "ioctl / open" --> LKM["task_telemetry.ko"]
        LKM --> Sysfs["/sys/class/telemetry_cls"]
    end

    Triage --> Reports[("reports/ (HTML + JUnit + Triage Bundles)")]
```

---

## Key Components

* **Kernel Space (`task_telemetry.ko`):** Out-of-tree Loadable Kernel Module (LKM) exposing a character device interface (`ioctl`) and `sysfs` attributes (`/sys/class/telemetry_cls`), protected by kernel mutex synchronization for safe multi-threaded access.
* **User Space Daemon (`monitor_cli`):** C11 system daemon interacting with the kernel driver over `ioctl` and `open`/`read` syscalls, engineered with graceful shutdown and fault-recovery behavior under abrupt `SIGKILL` termination.
* **HIL Test Harness (`QemuController`):** Python automation layer built over `pexpect` that manages headless `qemu-system-x86_64` lifecycle, custom `bzImage` + `initramfs` boot sequences, virtual block device attachment (`/dev/vda`), and deterministic serial console (`ttyS0`) command execution with return-code parsing.
* **Validation Suite & Triage (`pytest`):** Structured test suites utilizing custom `pytest` markers to validate functional paths, concurrency stress, and fault injection. On test failure, the **Automated Triage Collector** captures full `dmesg` ring buffers, serial console logs, and system state into `reports/` artifacts.

---

## Quick Start

### Prerequisites
* Docker Engine & GNU Make (zero host kernel headers or QEMU installation required).

### Build & Run Full Validation Suite
Clone the repository and execute the containerized build and test pipeline:

```bash
git clone [https://github.com/MaroAvraham/linux-hil-val-suite.git](https://github.com/MaroAvraham/linux-hil-val-suite.git)
cd linux-hil-val-suite

# Build the Ubuntu 22.04 toolchain image, compile kernel/user binaries, and run pytest
make docker-build && make test
```

### Targeted Test Execution
Run specific test categories using `pytest` markers inside the container:

```bash
# Run only kernel driver & ioctl boundary tests
make test PYTEST_ARGS="-m kernel"

# Run fault-injection and SIGKILL recovery scenarios
make test PYTEST_ARGS="-m fault"
```

---

## Repository Structure

```text
linux-hil-val-suite/
├── .github/workflows/
│   └── ci_validation.yml       # GitHub Actions CI pipeline with Docker/bzImage caching
├── docker/
│   └── Dockerfile              # Reproducible Ubuntu 22.04 build & QEMU runtime environment
├── driver/
│   ├── task_telemetry.c        # Linux Character Driver (ioctl, sysfs, mutex locking)
│   └── Makefile                # Out-of-tree kernel module kbuild configuration
├── daemon/
│   ├── monitor_cli.c           # User-space C telemetry & control daemon
│   └── Makefile
├── harness/
│   ├── qemu_controller.py      # pexpect-based QEMU serial controller & lifecycle manager
│   └── triage.py               # Failure artifact & dmesg log collector
├── tests/
│   ├── conftest.py             # Session/function QEMU fixtures & failure hooks
│   ├── test_driver_ioctl.py    # Kernel boundary & sysfs validation tests
│   └── test_fault_recovery.py  # Concurrency & SIGKILL resilience tests
├── Makefile                    # Top-level orchestration (docker-build, build, test, clean)
├── pytest.ini                  # Test runner configuration & custom markers
└── requirements.txt            # Python harness dependencies (pytest, pexpect, pytest-html)
```

---

## CI/CD & Triage Artifacts

Every push and pull request triggers the **Linux HIL Validation CI** workflow (`.github/workflows/ci_validation.yml`), which caches the Docker environment and compiled kernel assets before booting the virtual target.

Upon completion (including on failure via `if: always()`), the pipeline exports downloadable test artifacts from `reports/`:
* **HTML & JUnit XML Reports:** Detailed pass/fail execution metrics and timing breakdowns.
* **Triage Bundles:** Full `logs/serial.log` transcripts and kernel `dmesg` dumps captured at the exact moment of failure for root-cause debugging.
