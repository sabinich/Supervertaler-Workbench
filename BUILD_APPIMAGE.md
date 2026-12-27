# Building Supervertaler Workbench as AppImage

This guide builds Supervertaler Workbench as a Linux `.AppImage` from the current repository.

**Tested on:** Manjaro Linux (kernel 7.3.4-3-MANJARO, Python 3.14.9, PyInstaller 6.22.3) — original build. Verified on Ubuntu 24.04 (Python 3.12.3) and Fedora 41 (Python 3.13.9) as additional distribution checks.

**Note:** The application launches without the okapi-sidecar but has limited file format support (no DOCX, XLSX, PPTX, HTML, IDML, XLIFF, TMX, PO import/export). For full functionality, download the okapi-sidecar JAR and JRE bundles and place them alongside the AppImage.

## Prerequisites

- **Python 3.10+** (the project requires 3.10+)
- **Git**
- **appimagetool**
- **fuse** (for running AppImages, usually pre-installed on modern Linux)

**Build-time system dependencies:**

- **Ubuntu 24.04:** `libfuse2 fuse3 libglib2.0-0 libxkbcommon-x11-0 libdbus-1-3 file`
- **Fedora 41:** `fuse-libs fuse file gcc gcc-c++ make libX11-devel python3-devel libffi-devel`

**Runtime system dependencies (for GUI to work):**

- **Ubuntu:** `libgl1 libegl1`
- **Fedora:** `mesa-libGL mesa-libEGL freetype fontconfig dbus-libs`

## Step 1: Build the PyInstaller binary

```bash
# Clone the repository
git clone https://github.com/Supervertaler/Supervertaler-Workbench.git
cd Supervertaler-Workbench

# Create and activate a virtual environment (recommended)
python3 -m venv .venv-build
source .venv-build/bin/activate

# Install build dependencies
pip install --upgrade pip setuptools wheel pyinstaller
pip install -e .
pip install -r requirements.txt
```

### Linux-specific note on keyring

The project's `Supervertaler.spec` includes `keyring.backends.macOS` in the hiddenimports list. On Linux, this backend is not applicable. The build will succeed; the missing macOS keyring backend is simply not needed on Linux. The default backend on Linux is Secret Service (via libsecret).

### Create a Linux-specific spec file

The project's `Supervertaler.spec` is the Windows build spec and references `assets/icon.ico`. On Linux, you need to:

1. Exclude the okapi-sidecar (requires Java JAR + JRE which are not bundled)
2. Use the PNG icon instead of ICO
3. Remove macOS-specific hiddenimports
4. Disable UPX compression (otherwise `libpython3.12.so.1.0` is missing from the output)

Create `Supervertaler-linux.spec`:

```python
# -*- mode: python ; coding: utf-8 -*-
# Linux build spec - excludes okapi-sidecar

from PyInstaller.utils.hooks import collect_all

_llm_datas, _llm_binaries, _llm_hiddenimports = [], [], []
for _pkg in (
    "google.generativeai", "openai", "anthropic",
    "httpx", "httpcore", "h11", "sniffio", "anyio",
    "distro", "pydantic", "jiter",
    "vosk",
):
    _d, _b, _h = collect_all(_pkg)
    _llm_datas += _d
    _llm_binaries += _b
    _llm_hiddenimports += _h

a = Analysis(
    ["Supervertaler.py"],
    pathex=[],
    binaries=_llm_binaries,
    datas=_llm_datas + [
        ("pyproject.toml", "."),
        ("docs", "docs"),
        ("modules", "modules"),
        ("assets", "assets"),
        ("README.md", "."),
        ("CHANGELOG.md", "."),
        ("FAQ.md", "."),
        ("translations", "translations"),
    ],
    hiddenimports=[
        "PyQt6.QtCore",
        "PyQt6.QtGui",
        "PyQt6.QtWidgets",
        "PyQt6.QtWebEngineWidgets",
        "PIL",
        "keyring.backends.SecretService",
    ] + _llm_hiddenimports,
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[
        "PyQt5",
        "tkinter",
        "torch.cuda",
        "torch.distributed",
        "torch._C._cuda",
        "torch.backends.cuda",
        "torch.backends.cudnn",
        "triton",
        "tensorflow",
        "tensorboard",
        "keras",
        "notebook",
        "jupyter",
        "IPython",
        "pytest",
        "black",
        "isort",
        "mypy",
    ],
    noarchive=False,
    optimize=0,
)

pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name="Supervertaler",
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=False,
    console=False,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
    icon="assets/icon_256x256.png",
)

coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=False,
    upx_exclude=[],
    name="Supervertaler",
)
```

Build the executable:

```bash
pyinstaller --noconfirm --clean Supervertaler-linux.spec
```

This creates `dist/Supervertaler/` containing the bundled application.

> **Note:** The original `Supervertaler.spec` requires `okapi-sidecar/dist/okapi-sidecar.jar` which is not in the repository. You must create `Supervertaler-linux.spec` as shown above to build on Linux.

## Step 2: Prepare AppImage directory structure

```bash
# Create the AppImage output directory
mkdir -p /path/to/Supervertaler/AppImage

# Copy the built binary and _internal folder
cp -r dist/Supervertaler/* /path/to/Supervertaler/AppImage/

# Create the AppRun script
cat > /path/to/Supervertaler/AppImage/AppRun << 'EOF'
#!/bin/bash
dir="$(dirname "$(readlink -f "${0}")")"
exec "${dir}/Supervertaler" "$@"
EOF
chmod +x /path/to/Supervertaler/AppImage/AppRun

# Create desktop entry (mandatory - appimagetool aborts without this)
cat > /path/to/Supervertaler/AppImage/Supervertaler.desktop << 'EOF'
[Desktop Entry]
Name=Supervertaler
Comment=Supervertaler Workbench - CAT Tool
Exec=/Supervertaler
Icon=Supervertaler
Type=Application
Categories=Office;
EOF

# Copy the icon (256x256 is recommended)
cp assets/icon_256x256.png /path/to/Supervertaler/AppImage/Supervertaler.png
```

**Important:** The here-docs for `AppRun` and `Supervertaler.desktop` each require their own closing `EOF`. The `cp` command is not a here-doc and should not have one.

## Step 3: Build the AppImage

```bash
# Download appimagetool
wget -q "https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage" -O /tmp/appimagetool
chmod +x /tmp/appimagetool

# Build the AppImage (run from a different directory, e.g. /tmp)
cd /tmp
ARCH=x86_64 /tmp/appimagetool /path/to/Supervertaler/AppImage
```

The resulting AppImage will be at `/tmp/Supervertaler-x86_64.AppImage`.

> **Note:** appimagetool outputs the AppImage to the current working directory. Run it from `/tmp` or another directory, not the source directory.

## Step 4: Test the AppImage

```bash
# Make it executable
chmod +x Supervertaler-x86_64.AppImage

# Test with offscreen platform (works in containers without X11)
QT_QPA_PLATFORM=offscreen ./Supervertaler-x86_64.AppImage --help

# Or test with a real display (needs X11/Wayland)
./Supervertaler-x86_64.AppImage
```

**If the AppImage crashes on launch:**

1. **Check the AppRun script** - ensure it correctly references the binary path
2. **Check for missing system libraries** - run `ldd Supervertaler` and `ldd _internal/PyQt6/Qt6/plugins/platforms/libqxcb.so` from the extracted AppImage
3. **Check Qt platform plugins** - ensure `libqxcb.so` exists in `_internal/PyQt6/Qt6/plugins/platforms/`
4. **Check libpython** - ensure `libpython3.12.so.1.0` (or your version) exists in `_internal/`
5. **Test with offscreen platform** - `QT_QPA_PLATFORM=offscreen ./AppImage` to verify the app logic works without display

## Notes

- The AppImage is a self-contained executable that bundles all Python dependencies via PyInstaller
- **Okapi sidecar:** Required for full file format support. The JAR and JRE bundles need to be available. See `BUILD_MACOS.md` section 2 for okapi-sidecar build instructions (adapted for Linux).
- The icon `assets/icon_256x256.png` is used for the AppImage; you can replace it with your own
- For ARM64 systems, you may need to build separately or use QEMU user-mode emulation
- The `.desktop` file is mandatory for appimagetool - do not skip this step
- **UPX must be disabled** (`upx=False`) in the spec - otherwise `libpython3.12.so.1.0` is missing from the build output and the AppImage won't run

## Quick test after build

```bash
# From the directory containing the AppImage
QT_QPA_PLATFORM=offscreen ./Supervertaler-x86_64.AppImage --help
# Expected: Application starts and shows help/usage

# Or with a real display
./Supervertaler-x86_64.AppImage
# Expected: GUI window opens
```