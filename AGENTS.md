# AGENTS.md

## Project Overview

sp_vision_25 — Tongji University SuperPower team's 2025 RoboMaster auto-aiming vision system. Single C++ CMake project (not a monorepo), targeting Ubuntu on x86_64/aarch64.

## Cursor Cloud specific instructions

### Build

```bash
CC=gcc CXX=g++ cmake -B build
make -C build/ -j$(nproc)
```

The default compiler in the Cloud VM is Clang 18, which cannot link because `libstdc++` search paths mismatch (expects gcc-14, only gcc-13 is installed). Always pass `CC=gcc CXX=g++` when running cmake.

### Running executables

All built binaries need OpenVINO shared libraries on `LD_LIBRARY_PATH`:

```bash
LD_LIBRARY_PATH="/opt/intel/openvino_2024.6.0/runtime/lib/intel64:$LD_LIBRARY_PATH" ./build/<binary>
```

### Offline testing (no hardware required)

- `auto_aim_test` — Runs YOLO armor detection + tracking + aiming on pre-recorded video (`assets/demo/demo.avi`). Best "hello world" test.
- `planner_test_offline` — Runs MPC planner simulation. Requires config path and opens an interactive GUI window.
- `detector_video_test` — Runs YOLO detector on a video file.

### Lint

The repo uses `.clang-format` (Google-based style). Note: the trailing `...` YAML end-of-document marker in `.clang-format` causes a parse warning with clang-format 18; this is a known repo convention and does not affect formatting output.

### Key dependencies

- **System apt packages**: libopencv-dev, libfmt-dev, libeigen3-dev, libspdlog-dev, libyaml-cpp-dev, libusb-1.0-0-dev, nlohmann-json3-dev, libceres-dev, clang-format
- **OpenVINO 2024.6.0**: Installed at `/opt/intel/openvino_2024.6.0/` (symlink to extracted archive)
- **Camera SDKs**: HikRobot (`libMvCameraControl.so`) and MindVision (`libMVSDK.so`) are bundled in `io/hikrobot/lib/` and `io/mindvision/lib/`
- ROS 2 is optional (sentry targets only); build gracefully skips it if absent

### Notes

- This is a robotics application — most executables require physical hardware (cameras, CAN bus, serial ports). Only the `*_test` binaries with offline/demo data can run in a cloud VM.
- The demo video at `assets/demo/demo.avi` with quaternion data at `assets/demo/demo.txt` are the primary test assets.
- Build output goes to `build/` directory. The `build/` directory is gitignored.
