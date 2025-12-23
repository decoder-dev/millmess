# Rust Components

This directory contains the Rust components of the qaul.net project.

## Requirements

- Rust 1.85.0 or later
- For Linux: `protobuf-compiler`, `libdbus-1-dev`, `pkg-config`
- For Android: Android NDK
- For iOS: Xcode command line tools
- For Windows: Visual Studio Build Tools or MinGW

## Building

### Prerequisites

Install Rust toolchain:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup toolchain install 1.85.0
rustup default 1.85.0
```

### Linux Build

```bash
# Install system dependencies
sudo apt update
sudo apt install -y protobuf-compiler libdbus-1-dev pkg-config

# Build all components
cargo build --release
```

### Android Build

```bash
# Install Android targets
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android

# Install cargo-ndk
cargo install cargo-ndk

# Build for Android
cd libqaul
./build_libqaul_android.sh release
```

### iOS Build

```bash
# Install iOS targets
rustup target add aarch64-apple-ios x86_64-apple-ios

# Install cargo-lipo
cargo install cargo-lipo

# Build for iOS
cd libqaul
./build_libqaul_ios.sh
```

### Windows Build

```bash
# Install Windows targets (if needed)
rustup target add x86_64-pc-windows-gnu

# Build
cargo build --release
```

## Components

- `libqaul/` - Main library providing qaul.net functionality
- `clients/cli/` - Command-line interface
- `clients/qauld/` - Daemon/server component
- `libp2p_modules/` - Custom libp2p protocol implementations

## Development

```bash
# Run tests
cargo test

# Run clippy
cargo clippy

# Format code
cargo fmt
```