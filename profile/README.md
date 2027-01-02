# OneLuaPro

[![Latest release](https://img.shields.io/github/v/release/OneLuaPro/OneLuaPro)](https://github.com/OneLuaPro/OneLuaPro/releases/latest) [![winget package](https://img.shields.io/winget/v/OneLuaPro.OneLuaPro)](https://github.com/microsoft/winget-pkgs/tree/master/manifests/o/OneLuaPro/OneLuaPro) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/OneLuaPro/OneLuaPro/blob/main/LICENSE.txt)

**OneLuaPro** is a batteries-included Lua distribution for Windows: Lua 5.5 with more than 40 curated libraries, IDE integration and complete offline documentation. Every executable and DLL is code-signed, and it is ready to use without a package manager or Internet access.

## Why OneLuaPro

- **Nothing to build or download:** every library on this page comes prebuilt for Windows, with all its DLLs and dependencies, tested together and ready to `require`. No compiler, no package manager, no hunting for missing DLLs.
- **Code-signed:** binaries and installers are accepted by SmartScreen and corporate software policies.
- **Fast:** built with the Intel oneAPI compiler, switching automatically to AVX, AVX2 or AVX-512 depending on the CPU.
- **No admin rights needed:** install from ZIP or with the per-user installer; all documentation is available offline in the Help Center.
- **Work in an IDE:** write, run and debug Lua in Visual Studio Code with the OneLuaPro extensions, or in the included ZeroBrane Studio right after installation; luacheck and LDoc check and document your code.
- **Let an AI assistant write your program:** give the included `AGENTS.md` to the AI tool of your choice and describe your problem. The file tells it which libraries are installed, what each one is for and how to use it, so the AI builds on what you already have.
- **Control instruments and Windows applications:** talk to measurement devices over Ethernet, GPIB, USB or serial ports, switch and read digital lines with NI-DAQmx, and drive Excel, Word or any other COM application, straight from a Lua script.

## Quick Start

On Windows 10 and 11, install OneLuaPro with the Windows Package Manager:

```cmd
winget install OneLuaPro
```

This installs the MSI package. Or download the latest release from [GitHub Releases](https://github.com/OneLuaPro/OneLuaPro/releases/latest) and choose one of three packages:

| Package       | Admin rights | Start menu and PATH | Best for                            |
| ------------- | ------------ | ------------------- | ----------------------------------- |
| MSI package   | required     | automatic           | company-wide or scripted deployment |
| Setup (.exe)  | not required | automatic           | single user                         |
| ZIP archive   | not required | set PATH manually   | portable use                        |

With the ZIP archive, add the `bin` folder of the installation to `PATH`, e.g. `C:\Apps\OneLuaPro-<VERSION>-x64\bin`.

<details>
<summary>Unattended installation and removal with the MSI package</summary>

Run from an elevated command prompt to avoid the User Account Control prompt:

```cmd
:: Install into C:\Program Files\OneLuaPro
msiexec.exe /i OneLuaPro-<VERSION>-x64.msi /qb

:: Install into C:\Apps\OneLuaPro
msiexec.exe /i OneLuaPro-<VERSION>-x64.msi /qb INSTALL_ROOT="C:\Apps\OneLuaPro"

:: Remove from the default installation path
msiexec.exe /x OneLuaPro-<VERSION>-x64.msi /qb

:: Remove from a custom installation path
msiexec.exe /x OneLuaPro-<VERSION>-x64.msi /qb INSTALL_ROOT="C:\Apps\OneLuaPro"
```

</details>

### Working in an IDE

You do not need the command line: two IDEs are ready to use, both with code completion, run and step-by-step debugging.

- **Visual Studio Code:** install the OneLuaPro extensions (Lua language server and Lua debugger) from the [VS Code Marketplace](https://marketplace.visualstudio.com/search?term=oneluapro&target=VSCode&category=All%20categories&sortBy=Relevance) or from `<INSTALL_PATH>\opt\vscode`. They are code-signed and pre-configured; they only expect `lua.exe` in `PATH`.
- **ZeroBrane Studio** is also included and needs no setup. Start *Lua IDE - ZeroBrane Studio* from the Start menu, or with the ZIP archive `opt\ZeroBraneStudio\zbstudio.exe`.

<p align="center">
  <img src="./assets/olp-vscode-integration.png" alt="OneLuaPro in Visual Studio Code">
</p>

## System Requirements

- Windows 7 SP1, 10 or 11, 64-bit.
- A CPU with AVX: Intel Core 2nd generation or AMD FX (both 2011) or newer. Older CPUs stop with an "Illegal Instruction" error.

## What's Inside

Versions are shown as `v[Base]-[Commits]-[Hash]`: the stable base version, the number of changes since then, and the short hash of the exact source code. Missing a library? Tell us in the [Discussions](https://github.com/orgs/OneLuaPro/discussions).

### 💎 Core & Language

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [Lua](https://github.com/OneLuaPro/lua) | The Lua 5.5 programming language | `v5.5.1-2` |
| [lsleep](https://github.com/OneLuaPro/lsleep) | `sleep()` and `usleep()` for Lua | `v1.05-8-g12e73ae` |
| [lua-utf8](https://github.com/OneLuaPro/luautf8) | UTF-8 support | `v0.3.0-175-gc0e7bb1` |
| [luasystem](https://github.com/OneLuaPro/luasystem) | Platform-independent system calls | `v0.7.1-25-g46e1f76` |
| [Penlight](https://github.com/OneLuaPro/Penlight) | Python-style utility library | `v1.15.0-91-g754d539` |
| [say](https://github.com/OneLuaPro/say) | String localization | `v1.4.1-10-g3884cda` |

### 📊 Data Processing & Formats

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [dkjson](https://github.com/OneLuaPro/dkjson) | JSON in pure Lua | `v2.11-2` |
| [inifile](https://github.com/OneLuaPro/inifile) | INI file parser | `v1.1-4-gdf8553c` |
| [lcomplex](https://github.com/OneLuaPro/lcomplex) | Complex numbers | `v1.2.2` |
| [LPeg](https://github.com/OneLuaPro/LPeg) | Parsing Expression Grammars | `v1.1.0-8-gee0adb3` |
| [lua-cjson](https://github.com/OneLuaPro/lua-cjson) | Fast JSON encoding and decoding | `v2.1.0.20-19-g77b75fc` |
| [lua-zlib](https://github.com/OneLuaPro/lua-zlib) | zlib streaming compression | `v1.4-12-gf63889d` |
| [luacrc32c](https://github.com/OneLuaPro/luacrc32c) | Fast CRC-32C checksums | `v1.1.0` |
| [luaSGF](https://github.com/OneLuaPro/luaSGF) | Savitzky-Golay smoothing filter | `v2.1.0` |
| [lyaml](https://github.com/OneLuaPro/lyaml) | YAML encoding and parsing | `v6.2.9-0-30-g92c77c5` |

### 🗄️ Database Interfaces

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [lsqlite3](https://github.com/OneLuaPro/lsqlite3) | SQLite with the sqlean extensions | `v0.9.7-1` |
| [luasql](https://github.com/OneLuaPro/luasql) | ODBC, ADO, Oracle, MySQL/MariaDB,<br>PostgreSQL, SQLite, DuckDB, Firebird | `v2.8.1-225-gabd9d80` |

The DuckDB driver of luasql has these DuckDB extensions built in, so they work without Internet access: `core_functions`, `parquet`, `json`, `postgres_scanner`, `mysql_scanner`, `sqlite_scanner`, `odbc_scanner`, `httpfs`, `excel`, `fts`, `aws`, `azure`, `vss`, `spatial`.

### 🛠️ Development Tools

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [argparse](https://github.com/OneLuaPro/argparse) | Python-style command-line parser | `v0.7.2-10-g5f03dcf` |
| [cliargs](https://github.com/OneLuaPro/lua_cliargs) | Command-line argument parsing | `v3.0.2-16-g3aee2ec` |
| [ldoc](https://github.com/OneLuaPro/ldoc) | Documentation generator for Lua and C | `v1.5.0-34-gf2b9533` |
| [Local Lua Debugger](https://github.com/OneLuaPro/local-lua-debugger-vscode) | VS Code: debugging | `v0.4.1` |
| [Lua Language Server](https://github.com/OneLuaPro/vscode-lua-cmake) | VS Code: completion, diagnostics | `v3.19.4-0` |
| [luacheck](https://github.com/OneLuaPro/luacheck) | Static analyzer and linter | `v1.2.0-50-g85a137e` |
| [ZeroBrane Studio](https://github.com/OneLuaPro/ZeroBraneStudio) | Lightweight Lua IDE with debugger | `v2.01-15-g24fc4fbf` |

### 🖥️ GUI Development

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [wxLanesBridge](https://github.com/OneLuaPro/wxLanesBridge) | GUI updates from Lanes threads | `v1.1.0` |
| [wxLua](https://github.com/OneLuaPro/wxlua) | Native Windows GUIs with wxWidgets | `v3.2.0.2-40-g024aa52` |

### 🔌 Hardware & System Interfaces

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [librs232](https://github.com/OneLuaPro/librs232) | Serial ports (RS-232) | `v1.0.6-0` |
| [lua-ffi](https://github.com/OneLuaPro/lua-ffi) | Call C functions without writing C | `v1.3.0-56-gd58a58f` |
| [lua-term](https://github.com/OneLuaPro/lua-term) | Terminal colors and cursor control | `v0.8-9-gfb481f6` |
| [lua4882](https://github.com/OneLuaPro/lua4882) | GPIB instruments via NI-488.2 | `v1.3.0` |
| [luadaqmx](https://github.com/OneLuaPro/luadaqmx) | Digital I/O via NI-DAQmx | `v0.1.4` |
| [LuaFileSystem](https://github.com/OneLuaPro/luafilesystem) | Directories and file attributes | `v1.9.0-25-gd89eec2` |
| [luv](https://github.com/OneLuaPro/luv) | Asynchronous I/O with libuv | `v1.53.0-1-37-g43b7a51` |
| [moonusb](https://github.com/OneLuaPro/moonusb) | USB devices via libusb | `v0.1-36-g140cbc3` |

### 🛡️ Maintenance & System

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [distro](https://github.com/OneLuaPro/distro) | Distribution info and integrity check | `v2.1.1` |

### 🌐 Networking & Security

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [lcloud](https://github.com/OneLuaPro/lcloud) | Cloud storage: S3, Azure, Google | `v1.0.0` |
| [Lua-cURLv3](https://github.com/OneLuaPro/Lua-cURLv3) | HTTP(S), FTP and more with libcurl | `v0.3.13-10-gbb00065` |
| [lua-openssl](https://github.com/OneLuaPro/lua-openssl) | Cryptography, certificates and TLS | `v0.11.1-1-109-gd517adc` |
| [luaping](https://github.com/OneLuaPro/luaping) | ICMP ping | `v1.3.0` |
| [luasec](https://github.com/OneLuaPro/luasec) | TLS for LuaSocket | `v1.3.2-28-gac03003` |
| [luasocket](https://github.com/OneLuaPro/luasocket) | TCP, UDP and HTTP networking | `v3.1.0-105-ge07418c` |

### 🤖 Process Communication & Automation

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [LuaCOM](https://github.com/OneLuaPro/luacom) | Windows COM automation | `v1.4.1-126-g4df17d0` |

### 🧪 Software Engineering & Testing

| Package&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [busted](https://github.com/OneLuaPro/busted) | Unit testing framework | `v2.3.0-16-g701faea` |
| [Lanes](https://github.com/OneLuaPro/lanes) | Multithreading | `v4.0.0-53-gfc7de3f` |
| [luassert](https://github.com/OneLuaPro/luassert) | Assertions for tests | `v1.9.0-21-gd3639e5` |
| [lunit](https://github.com/OneLuaPro/lunit) | Unit testing | `v0.8.3-5-g7b477e9` |
| [mediator](https://github.com/OneLuaPro/mediator_lua) | Publish/subscribe event mediator | `v1.1.2-0-11-gc35e943` |

### Dependencies

The components above contain these libraries, built from source or linked in.

<details>
<summary>Show all dependencies</summary>

| Dependency&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Used by&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :-- | :-- | :-- |
| [arrow-nanoarrow](https://github.com/apache/arrow-nanoarrow) | luasql | `v0.10.0` |
| [AWS SDK for C++](https://github.com/aws/aws-sdk-cpp) | luasql | `v1.11.957` |
| [Azure Core](https://github.com/Azure/azure-sdk-for-cpp/tree/main/sdk/core/azure-core) | luasql | `v1.16.5` |
| [Azure Data Lake](https://github.com/Azure/azure-sdk-for-cpp/tree/main/sdk/storage/azure-storage-files-datalake) | luasql | `v12.17.0` |
| [Azure Identity](https://github.com/Azure/azure-sdk-for-cpp/tree/main/sdk/identity/azure-identity) | luasql | `v1.13.3` |
| [Azure Storage Blobs](https://github.com/Azure/azure-sdk-for-cpp/tree/main/sdk/storage/azure-storage-blobs) | luasql | `v12.19.1` |
| [Azure Storage Common](https://github.com/Azure/azure-sdk-for-cpp/tree/main/sdk/storage/azure-storage-common) | luasql | `v12.15.0` |
| [brotli](https://github.com/google/brotli) | Lua-cURLv3, luasql | `v1.2.1` |
| [CA bundle](https://curl.se/docs/caextract.html) | Lua-cURLv3, luasql | `2026-12-03` |
| [crc32c](https://github.com/OneLuaPro/crc32c) | luacrc32c | `v1.1.2-12-g10693bf` |
| [curl](https://github.com/curl/curl) | Lua-cURLv3, luasql | `v8.24.0` |
| [dlfcn-win32](https://github.com/OneLuaPro/dlfcn-win32) | lua-ffi | `v1.4.2-19-g614073d` |
| [DuckDB](https://github.com/duckdb/duckdb) | luasql | `v1.5.6` |
| [expat](https://github.com/libexpat/libexpat) | luasql | `v2.11.0` |
| [Firebird client](https://github.com/FirebirdSQL/firebird) | luasql | `v5.0.5` |
| [GDAL](https://github.com/OSGeo/gdal) | luasql | `v3.9.3` |
| [GEOS](https://github.com/libgeos/geos) | luasql | `v3.15.1` |
| [libffi](https://github.com/OneLuaPro/libffi) | lua-ffi | `v3.8.3-28-g9b7ab7d9` |
| [LibreSSL](https://github.com/OneLuaPro/libressl) | Lua-cURLv3, lua-openssl, luasec, luasql | `v4.4.1-1-gee624d8` |
| [libtiff](https://github.com/libsdl-org/libtiff) | luasql | `v4.7.2` |
| [libusb](https://github.com/OneLuaPro/libusb) | moonusb | `v1.0.30-227-g8d8bff26` |
| [libuv](https://github.com/libuv/libuv) | luv | `v1.52.1` |
| [libyaml](https://github.com/yaml/libyaml) | lyaml | `v0.2.7` |
| [MariaDB Connector/C](https://github.com/mariadb-corporation/mariadb-connector-c) | luasql | `v3.4.12` |
| [minizip-ng](https://github.com/zlib-ng/minizip-ng) | luasql | `v4.2.2` |
| [nghttp2](https://github.com/nghttp2/nghttp2) | Lua-cURLv3, luasql | `v1.72.0` |
| [nghttp3](https://github.com/ngtcp2/nghttp3) | Lua-cURLv3, luasql | `v1.20.0` |
| [ngtcp2](https://github.com/ngtcp2/ngtcp2) | Lua-cURLv3, luasql | `v1.27.1` |
| [nlohmann/json](https://github.com/nlohmann/json) | luasql | `v3.12.0` |
| [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client.html) | luasql | `v23.26.3.0.0` |
| [PostgreSQL client](https://github.com/OneLuaPro/postgres-connector-c) | luasql | `v18.7-1` |
| [PROJ](https://github.com/OSGeo/PROJ) | luasql | `v9.9.1` |
| [Savitzky-Golay-Filter](https://github.com/OneLuaPro/Savitzky-Golay-Filter) | luaSGF | `v2.0-17-g061caf4` |
| [sqlean](https://github.com/OneLuaPro/sqlean) | lsqlite3, luasql | `v0.28.4-22-g8b4e8c2` |
| [wil](https://github.com/microsoft/wil) | luasql | `v1.0.250325.1` |
| [wxWidgets](https://github.com/wxWidgets/wxWidgets) | wxLanesBridge, wxLua | `v3.2.12` |
| [zlib-ng](https://github.com/zlib-ng/zlib-ng) | Lua-cURLv3, lua-zlib, luasql | `v2.3.3` |
| [zstd](https://github.com/facebook/zstd) | Lua-cURLv3, luasql | `v1.6.0` |

</details>

SQLite itself is part of sqlean. Three packages need software that is not included and must be installed separately: luadaqmx the driver [NI-DAQmx](https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html), lua4882 the driver [NI-488.2](https://www.ni.com/en/support/downloads/drivers/download.ni-488-2.html), and luasql, only for Oracle databases, the [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client.html) (the table lists its SDK, which is only used for the build).

### Licenses

Most of these packages are under the MIT license. The others, grouped by license:

- **Apache-2.0:** arrow-nanoarrow, AWS SDK for C++, luv
- **BSD:** crc32c, inifile, zstd
- **LGPL:** GEOS, libusb, MariaDB Connector/C
- **wxWindows Library Licence:** wxLua, wxWidgets
- **Zlib:** minizip-ng, zlib-ng
- **Other licenses:** CA bundle (MPL-2.0), curl (curl), Firebird client (Interbase-1.0 AND IDPL-1.0), LibreSSL (OpenSSL AND ISC), libtiff (libtiff), Oracle Instant Client (Oracle-FDHUT), PostgreSQL client (PostgreSQL)

The original license texts of all packages are installed with OneLuaPro, in the file `THIRD-PARTY-NOTICES.txt` and in the folder `share\licenses`.

## Help and Feedback

- **Help Center:** all manuals are installed with OneLuaPro; open it from the Start menu or at `<INSTALL_PATH>\share\doc\index.html`.
- **Questions and suggestions:** [Discussions](https://github.com/orgs/OneLuaPro/discussions)
- **Bugs:** [Issues](https://github.com/OneLuaPro/OneLuaPro/issues)

## Building from Source

See the [OneLuaPro head repository](https://github.com/OneLuaPro/OneLuaPro).

## License

OneLuaPro itself is MIT-licensed. For the components see [Licenses](#licenses) above.
