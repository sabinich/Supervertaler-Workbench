# Building Supervertaler Workbench as AppImage

This guide builds Supervertaler Workbench as a Linux `.AppImage` from the current repository.

**Tested on:** Arch Linux (kernel 7.3.4-3-MANJARO) with Python 3.14.9, PyInstaller 6.22.3, and appimagetool (continuous build from 2023-03-08).

**Note on okapi-sidecar:** The application launches without the okapi-sidecar but has limited file format support (no DOCX, XLSX, PPTX, HTML, IDML, XLIFF, TMX, PO import/export). For full functionality, download the okapi-sidecar JAR and JRE bundles and place them alongside the AppImage, or provide them via a separate directory.

## Prerequisites

- **Python 3.10+** (the project requires 3.10+)
- **Git**
- **appimagetool** (for creating the AppImage)
- **Optional:linuxdeploy** / **linuxdeploy-plugin-qt** (for better desktop integration)

## Step 1: Build the PyInstaller binary

```bash
# Clone the repository
git clone https://github.com/Supervertaler/Supervertaler-Workbench.git
cd Supervertaler-Workbench

# Create a build virtual environment (recommended)
/opt/homebrew/bin/python3.11 -m venv .venv-build-macos
source .venv-build-macos/bin/activate
# Create and activate a virtual environment (recommended)
python3 -m venv .venv-build
source .venv-build/bin/activate

# Install dependencies
pip install --upgrade pip setuptools wheel pyinstaller
pip install -e .
pip install -r requirements.txt
```

Build the executable:
### Linux-specific note on keyring

The project's `Supervertaler.spec` includes `keyring.backends.macOS` in the hiddenimports list. On Linux, this backend is not applicable. You have two options:

1. **Use the spec as-is** - the build will succeed; the missing macOS keyring backend is simply not needed on Linux
2. **Create a Linux-specific spec** - copy `Supervertaler.spec` to `Supervertaler-linux.spec` and remove the macOS-specific imports

For the build to work on Linux, ensure `keyring` is installed (it is, via `requirements.txt`). The default backend on Linux is Secret Service (via libsecret).

### Build command

```bash
pyinstaller --noconfirm --clean --name Supervertaler Supervertaler.py \
  --distpath dist \
  --add-data "pyproject.toml:." \
  --add-data "docs:docs" \
  --add-data "modules:modules" \
  --add-data "assets:assets" \
  --add-data "README.md:." \
  --add-data "CHANGELOG.md:." \
  --add-data "FAQ.md:." \
  --add-data "translations:translations" \
  --hiddenimports PyQt6.QtCore \
  --hiddenimports PyQt6.QtGui \
  --hiddenimports PyQt6.QtWidgets \
  --hiddenimports PyQt6.QtWebEngineWidgets \
  --hiddenimports PIL \
  --hiddenimports google.generativeai \
  --hiddenimports openai \
  --hiddenimports anthropic \
  --hiddenimports httpx \
  --hiddenimports httpcore \
  --hiddenimports h11 \
  --hiddenimports sniffio \
  --hiddenimports anyio \
  --hiddenimports distro \
  --hiddenimports pydantic \
  --hiddenimports jiter \
  --hiddenimports vosk \
  --hiddenimports keyring.backends.macOS \
  --hiddenimports keyring.backends.macOS.api
```

This creates `dist/Supervertaler/` containing the bundled application.

> **Note:** The spec file references `assets/icon.ico` (Windows format). PyInstaller on Linux will warn but still build. If you need a Linux icon, create a Linux-specific spec that references `assets/icon_256x256.png` or `assets/icon.icns` instead.

## Step 2: Prepare AppImage directory structure

```bash
# Create the AppImage directory
mkdir -p /path/to/Supervertaler/AppImage

# Copy the built binary and _internal folder
cp -r dist/Supervertaler/* /path/to/Supervertaler/AppImage/

# Create AppRun script
cat > /path/to/Supervertaler/AppImage/AppRun << 'EOF'
#!/bin/bash
# AppImage entry point
# The binary is embedded in the squashfs at /Supervertaler/Supervertaler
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

# Copy the icon
cp assets/icon_256x256.png /path/to/Supervertaler/AppImage/Supervertaler.png
```

**Important:** Do not include a stray `EOF` after the icon copy command. The here-doc for `AppRun` and `Supervertaler.desktop` each require their own closing `EOF`, but the `cp` command is not a here-doc and should not have one.

## Step 3: Build the AppImage

```bash
# Download appimagetool if not already present
wget -q "https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage" -O /tmp/appimagetool
chmod +x /tmp/appimagetool

# Build the AppImage
/tmp/appimagetool /path/to/Supervertaler/AppImage
```

The resulting AppImage will be at:
```
/path/to/Supervertaler/AppImage/Supervertaler-x86_64.AppImage
```

## Step 4: Test the AppImage

```bash
# Make it executable and run
chmod +x Supervertaler-x86_64.AppImage
./Supervertaler-x86_64.AppImage --help
# or
./Supervertaler-x86_64.AppImage
```

## Step 5: Post-build adjustments (if needed)

If the AppImage crashes on launch:

1. **Check the AppRun script** - ensure it correctly references the binary path (relative path from the squashfs root)
2. **Verify the desktop entry** - the `Exec` field should match the binary name (`/Supervertaler`)
3. **Check icons** - ensure `Supervertaler.png` exists and is accessible

### Troubleshooting from session experience:

- **Core dump on launch**: The AppRun script must use a relative path (`${dir}/Supervertaler`) not an absolute path like `/usr/bin/supervertaler`. The squashfs mounts at a temporary directory and the AppRun is executed from there.
- **Desktop file not found error**: appimagetool requires a `.desktop` file. Create one as shown above.
- **Icon not found warning**: appimagetool warns about missing `.png/.svg/.xpm` files. Copy the icon as shown. The warning is non-fatal.
- **Okapi sidecar**: The application launches without the okapi-sidecar but has limited file format support. For full functionality, download the okapi-sidecar JAR and JRE bundles from GitHub releases and place them appropriately.

## Notes

- The AppImage is a self-contained executable that bundles all dependencies
- **Okapi sidecar**: The application requires the Okapi sidecar (Java JAR + JRE) for full file format support (DOCX, XLSX, PPTX, HTML, IDML, XLIFF, TMX, PO, and more). Without it, the app launches but has limited import/export capabilities.
- To include the okapi-sidecar, download the JAR and JRE bundles and place them alongside the AppImage, or provide them via a separate directory
- The icon `assets/icon_256x256.png` is used for the AppImage; you can replace it with your own
- For ARM64 systems, you may need to build separately or use QEMU user-mode emulation
- For ARM64 systems, you may need to build separately or use QEMU user-mode emulation
- The `.desktop` file is mandatory for appimagetool - do not skip this step
- The spec file `Supervertaler.spec` is the Windows build spec. It works on Linux but produces warnings about icon format and macOS-specific hiddenimports

## Quick test after build

```bash
# From the directory containing the AppImage
./Supervertaler-x86_64.AppImage
# Expected: Application launches (may show limited functionality without okapi-sidecar)
```
