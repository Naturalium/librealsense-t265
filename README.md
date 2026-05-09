# librealsense-t265

Intel RealSense T265 트래킹 카메라용 librealsense SDK (v2.51.1) 빌드본입니다.  
Intel이 공식 지원을 종료한 T265를 **Ubuntu 24.04 / GCC 13** 환경에서 빌드할 수 있도록 패치했습니다.

---

## 변경 사항 (upstream v2.51.1 대비)

| 파일 | 변경 내용 | 이유 |
|------|----------|------|
| `third-party/pybind11/CMakeLists.txt` | pybind11 v2.6.2 → **v2.11.1** | Python 3.12 / GCC 13 호환성 |
| `wrappers/python/pyrs_device.cpp` | `#include <iostream>` 추가 | GCC 13 implicit include 제거로 인한 컴파일 오류 수정 |
| `src/libusb/libusb.h` | 공백 정리 | 코드 스타일 |

---

## 사전 빌드 바이너리 다운로드

> Ubuntu 22.04 / 24.04 x86-64 기준으로 빌드됐습니다.

**[Releases 페이지](https://github.com/Naturalium/librealsense-t265/releases)** 에서 `librealsense2.so` 다운로드

### 설치

```bash
# 다운로드한 .so를 시스템에 설치
sudo cp librealsense2.so.2.51.1 /usr/local/lib/
sudo ln -sf /usr/local/lib/librealsense2.so.2.51.1 /usr/local/lib/librealsense2.so.2
sudo ln -sf /usr/local/lib/librealsense2.so.2 /usr/local/lib/librealsense2.so
sudo ldconfig

# 헤더 파일 설치 (Python 바인딩만 사용할 경우 불필요)
sudo cp -r include/librealsense2 /usr/local/include/
```

### pyrealsense2 (Python 바인딩) 설치

```bash
pip install pyrealsense2==2.51.1.4399
```

> pip 패키지가 시스템 `.so`와 버전이 맞지 않을 경우 직접 빌드 필요 (아래 참고)

---

## 직접 빌드

### 의존성

```bash
sudo apt install -y \
    cmake build-essential libusb-1.0-0-dev \
    libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev \
    python3-dev
```

### 빌드

```bash
git clone https://github.com/Naturalium/librealsense-t265.git
cd librealsense-t265
mkdir build && cd build

cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_PYTHON_BINDINGS=ON \
    -DPYTHON_EXECUTABLE=$(which python3) \
    -DBUILD_EXAMPLES=OFF \
    -DBUILD_GRAPHICAL_EXAMPLES=OFF

make -j$(nproc)
sudo make install
sudo ldconfig
```

---

## T265 udev 규칙 설정 (USB 권한)

```bash
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```

---

## 관련 프로젝트

- [T265-VIO](https://github.com/Naturalium/T265-VIO) — 이 SDK 위에서 동작하는 EKF 기반 Visual-Inertial Odometry 구현

---

## 참고

- Upstream: [IntelRealSense/librealsense](https://github.com/IntelRealSense/librealsense) (v2.51.1, T265 마지막 지원 버전)
- License: Apache 2.0
