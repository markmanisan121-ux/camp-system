# CAMP SYSTEM - Tauri Desktop App Build Guide

This guide will help you build the CAMP SYSTEM as a standalone Windows EXE file using Tauri.

## Prerequisites

### 1. Install Rust

Download and install Rust from https://rustup.rs/

```bash
# On Windows, download and run rustup-init.exe from https://rustup.rs
# Or use this command in PowerShell:
winget install Rustlang.Rustup
```

After installation, restart your terminal and verify:
```bash
rustc --version
cargo --version
```

### 2. Install Node.js

Make sure you have Node.js 18+ installed:
```bash
node --version
```

### 3. Install pnpm (if not already installed)

```bash
npm install -g pnpm
```

### 4. Install Tauri CLI

```bash
pnpm add -D @tauri-apps/cli@latest
```

### 5. Windows Build Tools (Windows only)

You need the Microsoft C++ Build Tools:

1. Download from: https://visualstudio.microsoft.com/visual-cpp-build-tools/
2. Run the installer
3. Select "Desktop development with C++" workload
4. Install and restart your computer

## Building the App

### Step 1: Install Dependencies

```bash
cd camp-system
pnpm install
```

### Step 2: Test Development Mode

First, test that everything works in development:

```bash
pnpm tauri:dev
```

This will:
- Start the Next.js dev server
- Open the Tauri window with hot reload

### Step 3: Build for Production

To create the EXE installer:

```bash
pnpm tauri:build
```

This will:
1. Build the Next.js app with static export
2. Compile the Rust code
3. Create the installer

### Step 4: Find Your EXE

After building, find your files in:

```
src-tauri/target/release/
├── camp-system.exe          # Standalone EXE
└── bundle/
    ├── nsis/
    │   └── CAMP SYSTEM_1.0.0_x64-setup.exe    # NSIS Installer
    └── msi/
        └── CAMP SYSTEM_1.0.0_x64.msi          # MSI Installer
```

## App Icons (IMPORTANT - Run Before Building)

The project includes an icon generator script that creates all required icons including the Windows ICO file. **You must run this before building:**

```bash
pnpm generate-icons
```

This will generate all required icons from `src-tauri/icons/icon.png`:
- 32x32.png
- 128x128.png
- 128x128@2x.png
- 256x256.png
- **icon.ico** (required for Windows)

### Custom Icon

To use your own icon:
1. Replace `src-tauri/icons/icon.png` with your 512x512 PNG
2. Run `pnpm generate-icons`

### Icon Generation Errors

If you get an error about missing `icon.ico`, make sure to run `pnpm generate-icons` first.

## Troubleshooting

### Build Fails with Rust Errors

Make sure Rust is up to date:
```bash
rustup update
```

### Missing WebView2

On older Windows versions, you may need to install WebView2:
https://developer.microsoft.com/en-us/microsoft-edge/webview2/

### Port 3000 Already in Use

Change the dev port in `src-tauri/tauri.conf.json`:
```json
"devUrl": "http://localhost:3001"
```

And update your Next.js dev command in package.json:
```json
"dev": "next dev -p 3001"
```

## Distribution

The NSIS installer (`*-setup.exe`) is recommended for distribution. It will:
- Install the app to Program Files
- Create Start Menu shortcuts
- Add uninstaller

For enterprise deployment, use the MSI installer.

## System Requirements

The built app requires:
- Windows 10/11 (64-bit)
- WebView2 Runtime (usually pre-installed on Windows 10/11)
- ~50MB disk space
