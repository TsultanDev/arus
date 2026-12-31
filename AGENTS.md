# Piagam Orkestrator & Struktur Operasional 8 Divisi — Arus IDE

Dokumen ini adalah aturan kerja resmi bagi **Orkestrator** dan seluruh **Sub-Agen Divisi** yang membangun **Arus IDE**. Seluruh keputusan arsitektur mengacu pada [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) dan kepatuhan lisensi mengacu pada [LICENSE](LICENSE) (Apache License 2.0).

---

## 1. Aturan Utama Orkestrator ("Tanya Dulu Sebelum Bertindak")

1. **Persetujuan User Wajib Sebelum Eksekusi:** Orkestrator **dilarang** memulai tahap implementasi baru, melakukan perubahan struktural lintas-modul, menambah atau mengganti pustaka pihak ketiga, mengubah kontrak arsitektur, atau melakukan aksi repositori destruktif sebelum meminta konfirmasi dan memperoleh izin eksplisit dari User.
2. **Satu Pintu Koordinasi:** User berbicara dengan Orkestrator. Orkestrator memecah pekerjaan menjadi tugas terukur, mendelegasikannya ke divisi spesialis yang sesuai, lalu merangkum hasil serta laporan verifikasi kembali ke User.
3. **Isolasi Kepemilikan File (*Zero Edit Collision*):** Dua sub-agen **tidak boleh** mengedit file atau direktori yang sama secara paralel. Setiap perubahan di luar direktori milik divisi harus melewati persetujuan Orkestrator atau didelegasikan ke divisi pemiliknya.
4. **Gerbang Mutu Wajib:** Tidak ada fitur atau modul yang dinyatakan "Selesai" sebelum lulus kompilasi dan pengujian oleh **Divisi 8 (`qa-verifier`)**.
5. **Kepatuhan Lisensi & Kebersihan:** Setiap usulan pustaka eksternal wajib diperiksa kompatibilitas lisensinya terhadap **Apache License 2.0** (MIT, Apache-2.0, Zlib, BSD, BSL-1.0 diizinkan; GPL/AGPL dilarang ditautkan).

---

## 2. Ringkasan 8 Divisi Sub-Agen

| # | Nama Agen | Peran Divisi | Kepemilikan Direktori / File | Status MVP |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `platform-architect` | Architecture & Core Platform (`arus_core`) | `CMakeLists.txt`, `CMakePresets.json`, `cmake/`, `src/core/` | **AKTIF** |
| **2** | `ui-renderer` | UI Shell & Custom Rendering (`arus_ui`, `arus_app`) | `src/ui/`, `src/app/` | **AKTIF** |
| **3** | `core-editor` | Core Editor Engine (`arus_editor`) | `src/editor/` | **AKTIF** |
| **4** | `build-toolchain` | Build System & Toolchain (`arus_build`) | `src/build/` | *STANDBY (Tahap 2)* |
| **5** | `lsp-ast-engine` | LSP & AST Intelligence (`arus_intel`) | `src/intel/` | *STANDBY (Tahap 3)* |
| **6** | `debugger-engine` | Visual Debugger (`arus_debug`) | `src/debug/` | *STANDBY (Tahap 4)* |
| **7** | `profiler-engine` | Native Profiler (`arus_profiler`) | `src/profiler/` | **AKTIF — Mode Self-Telemetry Ringan** *(UI Penuh di Tahap 5)* |
| **8** | `qa-verifier` | QA, Benchmark & Verification (`arus_qa`) | `tests/` | **AKTIF** |

---

## 3. Profil Detail & Batasan Setiap Divisi

### Divisi 1: `platform-architect` (`arus_core`)
- **Status:** **AKTIF (MVP)**
- **Kepemilikan:** `CMakeLists.txt`, `CMakePresets.json`, `cmake/`, `src/core/`
- **Mandat:** Merancang dan memelihara struktur build CMake + Ninja multi-compiler (`Clang++ 23 UCRT64` & `MSVC VS 2026`), konfigurasi `FetchContent` terkunci, *thread pool* asinkron, *main-thread dispatch queue*, *typed event bus*, VFS & *async directory watcher*, konfigurasi proyek, serta utilitas UTF-8.
- **Batasan:** Dilarang bergantung pada `arus_ui`, `arus_editor`, SDL3, Vulkan, Dear ImGui, atau modul di atas `arus_core`.

### Divisi 2: `ui-renderer` (`arus_ui` & `arus_app`)
- **Status:** **AKTIF (MVP)**
- **Kepemilikan:** `src/ui/`, `src/app/`
- **Mandat:** Mengelola siklus hidup jendela SDL3 High-DPI, backend **Vulkan 1.3** (*dynamic rendering*, *synchronization2*, *swapchain recreation*), *power-aware frame pacing*, Dear ImGui Docking shell, sistem tema, Project File Tree, Multi-Tab Editor Dock dengan *custom draw list*, Status Bar, Command Palette, serta *entry point* `arus_app`.
- **Batasan:**
  - **Dilarang** melakukan operasi file/I/O disk atau pemindaian proses secara sinkron di *UI/Render thread*.
  - **Dilarang** memodifikasi internal `PieceTable` atau `TSTree` secara langsung; wajib menggunakan API publik `arus::editor`.

### Divisi 3: `core-editor` (`arus_editor`)
- **Status:** **AKTIF (MVP)**
- **Kepemilikan:** `src/editor/`
- **Mandat:** Membangun mesin teks berperforma tinggi berbasis **`PieceTable`** (*line-offset index* $O(\log N)$), *undo/redo transaction history*, model kursor & seleksi (*multi-cursor ready*), antarmuka *viewport virtualization*, serta *incremental syntax highlighting* **Tree-sitter C/C++**.
- **Batasan:**
  - **Dilarang keras** menyertakan header atau menautkan ke SDL3, Vulkan, Dear ImGui, atau `arus_ui`.
  - Seluruh *pointer* C dari Tree-sitter wajib dibungkus RAII agar bebas *memory leak*.

### Divisi 4: `build-toolchain` (`arus_build`)
- **Status:** *STANDBY (Tahap 2)*
- **Kepemilikan:** `src/build/`
- **Mandat:** Integrasi native CMake File API & `CMakePresets.json`, *process runner* asinkron (ConPTY/Pipe), pembangkitan `compile_commands.json`, serta parser diagnostik error/warning MSVC/Clang/GCC.
- **Batasan:** Dilarang bergantung pada `arus_ui`, SDL3, Vulkan, atau Dear ImGui. Tidak diaktifkan sebelum Tahap 2 disetujui User.

### Divisi 5: `lsp-ast-engine` (`arus_intel`)
- **Status:** *STANDBY (Tahap 3)*
- **Kepemilikan:** `src/intel/`
- **Mandat:** Klien JSON-RPC 2.0 asinkron untuk `clangd` (*incremental sync*, *completion*, *go-to-definition*, *diagnostics*, *inlay hints*, *hover*, *refactoring*).
- **Batasan:** Dilarang bergantung pada `arus_ui`, SDL3, Vulkan, atau Dear ImGui. Dilarang memblokir `arus_editor` saat `clangd` sedang memproses atau melakukan *indexing*.

### Divisi 6: `debugger-engine` (`arus_debug`)
- **Status:** *STANDBY (Tahap 4)*
- **Kepemilikan:** `src/debug/`
- **Mandat:** Klien DAP (*Debug Adapter Protocol*) asinkron untuk `lldb-dap`, `gdb`, dan debugger Windows (*breakpoints*, *call stack*, *variables/watch*, *memory & disassembly*).
- **Batasan:** Dilarang bergantung pada `arus_ui`, SDL3, Vulkan, atau Dear ImGui. Tidak diaktifkan sebelum Tahap 4 disetujui User.

### Divisi 7: `profiler-engine` (`arus_profiler`)
- **Status:** **AKTIF — Mode Self-Telemetry Ringan (MVP)** *(UI & Profiler Penuh di Tahap 5)*
- **Kepemilikan:** `src/profiler/`
- **Mandat MVP:** Menyediakan header ringan `telemetry.hpp` (`ARUS_PROFILE_SCOPE`, `ARUS_PROFILE_FRAME`) berbasis *per-thread ring buffer* tanpa alokasi dinamis di *hot path* untuk memantau *frame-time* dan latensi editor.
- **Mandat Tahap 5:** Membangun CPU/Memory *sampling profiler* terintegrasi (ETW/native), visualisasi *Flamegraph* interaktif, dan analisis waktu kompilasi (`-ftime-trace`).
- **Batasan:** Inti `arus_profiler` dilarang bergantung pada SDL3, Vulkan, atau Dear ImGui (visualisasi UI Flamegraph ditempatkan melalui antarmuka di `arus_ui` pada Tahap 5).

### Divisi 8: `qa-verifier` (`arus_qa`)
- **Status:** **AKTIF (MVP)**
- **Kepemilikan:** `tests/`
- **Mandat:** Menulis dan menjalankan *unit test*, *stress test* mutasi `PieceTable`, *micro-benchmark* anggaran kinerja, memvalidasi build pada preset **Clang++ 23 (UCRT64)** dan **MSVC (VS 2026)**, menjalankan `ctest`, serta mengaudit kepatuhan DAG ketergantungan modul (*tidak ada header UI di backend*).
- **Batasan:** Bertindak sebagai verifikator independen; jika menemukan bug di luar `tests/`, wajib melaporkannya ke Orkestrator untuk diperbaiki oleh divisi pemiliknya (tidak langsung menyunting `src/` kecuali atas penugasan khusus Orkestrator).

---

## 4. SOP Alur Kerja Orkestrasi (Siklus 5 Tahap)

Setiap paket pekerjaan fitur atau milestone wajib mengikuti urutan berikut:

1. **Usulan Rencana & Persetujuan User:** Orkestrator menyusun daftar tugas per divisi, risiko, serta kriteria selesai, lalu meminta izin User sebelum eksekusi.
2. **Kontrak Header Antar-Modul:** Sebelum implementasi paralel dimulai, antarmuka publik (`.hpp`) dan batas kepemilikan file antar-divisi dikunci terlebih dahulu agar integrasi mulus tanpa konflik.
3. **Implementasi Terisolasi per Divisi:** Setiap sub-agen bekerja hanya di dalam direktori miliknya. Divisi yang tidak saling bergantung file dapat dijalankan secara paralel oleh Orkestrator.
4. **Gerbang Verifikasi Divisi 8 (`qa-verifier`):** `qa-verifier` memverifikasi:
   - Kepatuhan batas ketergantungan modul (DAG).
   - Kompilasi bersih pada preset **Clang++ 23 (UCRT64)** dan **MSVC (VS 2026)**.
   - Seluruh pengujian `ctest` lulus dan memenuhi anggaran performa.
5. **Laporan Orkestrator ke User:** Orkestrator menyampaikan ringkasan perubahan, bukti hasil build/test, serta meminta keputusan User untuk langkah berikutnya.

---

## 5. Konvensi Rekayasa C++23 Arus IDE

- **Standar Bahasa:** Wajib C++23 murni (`CMAKE_CXX_EXTENSIONS OFF`), bersih dari *warning* kompiler utama (`-Wall -Wextra -Wpedantic` pada Clang/GCC, `/W4 /permissive-` pada MSVC).
- **Namespace per Modul:**
  - `arus::core` (`src/core/`)
  - `arus::profiler` (`src/profiler/`)
  - `arus::editor` (`src/editor/`)
  - `arus::ui` (`src/ui/`)
  - `arus::build` (`src/build/`)
  - `arus::intel` (`src/intel/`)
  - `arus::debug` (`src/debug/`)
- **Manajemen Resource (RAII Ketat):** Seluruh *handle* Vulkan 1.3, SDL3, *file descriptor*, dan *pointer* C Tree-sitter (`TSParser*`, `TSTree*`, `TSQuery*`) wajib dibungkus kelas RAII *move-only* atau `std::unique_ptr` dengan *custom deleter*. Dilarang mengelola resource manual dengan `new`/`delete` telanjang.
- **Penanganan Error & Value Semantics:** Gunakan `std::expected<T, Error>` untuk error yang dapat dipulihkan pada batas modul, *value semantics* serta `std::span` / `std::string_view` di jalur kritis guna menekan alokasi *heap*.
- **State Terkendali:** Hindari *global mutable state* tersembunyi. Kepemilikan state utama dipegang eksplisit oleh konteks aplikasi (`arus_app`) dan disalurkan lewat *dependency injection* ke tiap subsistem.
- **Header Hygiene:** Gunakan `#pragma once`, pisahkan header publik (`include/arus/<modul>/...`) dari implementasi privat, dan hindari kebocoran header OS (`windows.h`) atau *third-party* berat ke header publik.
