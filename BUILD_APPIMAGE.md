# Building Supervertaler Workbench as AppImage

This guide builds Supervertaler Workbench as a Linux `.AppImage` from the current repository.

**Based on session experience:** The AppImage build process works, but the resulting binary needs proper AppRun scripting and desktop integration. The okapi-sidecar is required for full file format support.

## Prerequisites

- **Python 3.10+** (the project requires 3.10+)
- **Git**
- **appimagetool** (for creating the AppImage)
- **fuse** (for running AppImages, usually pre-installed on modern Linux)

## Step 1: Build the PyInstaller binary

```bash
# Clone the repository
git clone https://github.com/Supervertaler/Supervertaler-Workbench.git
cd Supervertaler-Workbench

# Create and activate a virtual environment (recommended but not strictly required)
python3 -m venv .venv-build
source .venv-build/bin/activate

# Install dependencies
pip install --upgrade pip setuptools wheel pyinstaller
pip install -e .
pip install -r requirements.txt
```

Build the executable using the project's spec file:

```bash
pyinstaller --noconfirm --clean Supervertaler.spec
```

This creates `dist/Supervertaler/` containing the bundled application.

## Step 2: Prepare AppImage directory structure

```bash
# Create the AppImage output directory
mkdir -p /path/to/Supervertaler/AppImage

# Copy the built binary and _internal folder
cp -r dist/Supervertaler/* /path/to/Supervertaler/AppImage/

# Create the AppRun script - this is critical for the AppImage to work
cat > /path/to/Supervertaler/AppImage/AppRun << 'EOF'
#!/bin/bash
# AppImage entry point
# The binary is embedded at /usr/bin/supervertaler inside the squashfs
# We need to exec the binary from the squashfs root
dir="$(dirname "$(readlink -f "${0}")")"
exec "${dir}/Supervertaler" "$@"
EOF
chmod +x /path/to/Supervertaler/AppImage/AppRun

# Create desktop entry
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
EOF
```

## Step 3: Build the AppImage

```bash
# Download appimagetool (continuous build)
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

1. **Check the AppRun script** - ensure it correctly references the binary path
2. **Verify the desktop entry** - the `Exec` field should match the binary name
3. **Check icons** - ensure `Supervertaler.png` exists and is accessible

### Troubleshooting from session experience:

- **Core dump on launch**: The AppImage was created but `AppRun` was initially pointing to `/usr/bin/supervertaler` which didn't exist. Fixed by using a relative path `${dir}/Supervertaler`.
- **Desktop file not found error**: appimagetool requires a `.desktop` file. Create one as shown above.
- **Icon not found**: appimagetool warns about missing `.png/.svg/.xpm` files. Copy the icon as shown.
- **Okapi sidecar**: The application launches without the okapi-sidecar but has limited file format support (no DOCX, XLSX, PPTX, HTML, IDML, XLIFF, TMX, PO import/export). For full functionality, download the okapi-sidecar JAR and JRE and place them alongside the AppImage, or provide them via a separate directory.

## Notes

- The AppImage is a self-contained executable that bundles all Python dependencies via PyInstaller
- **Okapi sidecar**: Required for full file format support. The JAR and JRE bundles need to be available. See `BUILD_MACOS.md` section 2 for okapi-sidecar build instructions (adapted for Linux).
- The icon `assets/icon_256x256.png` is used for the AppImage; you can replace it with your own
- For ARM66 systems, you may need to build separately or use QEMU user-mode emulation
- The `.desktop` file is mandatory for appimagetool - do not skip this step

## Quick test after build

```bash
# From the directory containing the AppImage
./Supervertaler-x86_64.AppImage
# Expected: Application launches (may show limited functionality without okapi-sidecar)
```