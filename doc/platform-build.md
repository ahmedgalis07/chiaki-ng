
# Platform-specific build instructions

## Fedora

On Fedora, build dependencies can be installed via:

```
sudo dnf install cmake make qt5-qtmultimedia-devel qt5-qtsvg-devel qt5-qtbase-gui ffmpeg-devel opus-devel openssl-devel python3-protobuf protobuf-c protobuf-devel qt5-rpm-macros SDL2-devel libevdev-devel systemd-devel speexdsp
```

Then, Chiaki builds just like any other CMake project:
```
git submodule update --init
mkdir build && cd build
cmake ..
make
```

In order to utilize hardware decoding, necessary VA-API component needs to be installed separately depending on your GPU. For example on Fedora:

* **Intel**: `libva-intel-driver`(majority laptop and desktop) OR `libva-intel-hybrid-driver`(most netbook with Atom processor)
* **AMD**: Already part of default installation
* **Nvidia**: `libva-vdpau-driver`

## Windows

Windows support is reduced to the absolute minimum for maintainability.
Official Windows builds use AppVeyor with the Visual Studio 2019 x64 toolchain, invoked from an MSYS2 shell. The build script configures CMake with Ninja and `cl` (`-DCMAKE_C_COMPILER=cl`, `-DCMAKE_C_FLAGS="-we4013"`); it builds FFmpeg with the MSVC toolchain, enables D3D11VA and DXVA2 H.264/HEVC acceleration, and runs the unit tests. On Intel graphics such as the UHD 620, Windows auto-selection prefers D3D11VA, retries DXVA2 if D3D11VA initialization fails, and retains software decoding as the final fallback. See [scripts/appveyor-win.sh](../scripts/appveyor-win.sh) for the complete dependency setup and build commands.

Other methods of building, including MinGW, may work but are not officially supported.
