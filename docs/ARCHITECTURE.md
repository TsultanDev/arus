# Blueprint Arsitektur & Spesifikasi Teknis — Arus IDE

> **Status Dokumen:** Draf Fondasi (Langkah 1A — Menunggu Review User)  
> **Repositori:** `arus`  
> **Lisensi Proyek:** Apache License 2.0 ([LICENSE](../LICENSE))

---

## 1. Visi, Filosofi & Kepatuhan Lisensi

### 1.1 Visi Produk
**Arus IDE** adalah *Integrated Development Environment* (IDE) C/C++ skala penuh sekelas **CLion** dan **Visual Studio**, namun dirancang ulang dari nol dengan arsitektur *native* modern yang sangat ringan, responsif (*zero UI-thread blocking*), rendah memori, dan dilengkapi **Native Profiler terintegrasi** sebagai warga kelas satu (*first-class citizen*).

### 1.2 Prinsip Rekayasa Utama
1. **Latensi Rendah & Responsif Tanpa Henti:** *UI/Render thread* hanya bertugas memproses event input dan merender frame GPU. Operasi I/O disk, pemindaian direktori, *parsing* AST besar, eksekusi kompiler, komunikasi LSP/DAP, dan pengumpulan profil wajib berjalan asinkron di *worker thread*.
2. **Dekoupling Keras (*Headless-First*):** Mesin editor dan seluruh subsistem *backend* harus dapat dikompilasi dan diuji secara *headless* tanpa bergantung pada SDL3, Vulkan, ataupun Dear ImGui.
3. **Kinerja Terukur (*Profile-Driven*):** Setiap subsistem kritis memiliki anggaran waktu (*frame/keystroke budget*) yang diukur terus-menerus oleh telemetri internal Divisi 7 dan diverifikasi oleh Divisi 8.
4. **Portabilitas Lintas-Platform (*Windows-First*):** Pengembangan dan optimasi awal berfokus pada Windows 10/11 (x64), sementara seluruh antarmuka platform diisolasi agar portabel ke Linux dan macOS.

### 1.3 Kepatuhan Lisensi
Proyek ini berlisensi **Apache License 2.0**. Oleh karena itu:
- Seluruh pustaka pihak ketiga **wajib** memiliki lisensi permisif yang kompatibel: **MIT**, **Apache-2.0**, **Zlib**, **BSD-2/3-Clause**, atau **BSL-1.0**.
- **Dilarang keras** memasukkan dependensi berlisensi *copyleft* kuat (GPL/AGPL) ke dalam artefak biner maupun *static/dynamic link* Arus IDE. (Alat eksternal terpisah seperti `gdb`, `clangd`, atau compiler yang dijalankan sebagai proses terpisah diperbolehkan.)

---

## 2. Stack Teknologi Terkunci

Seluruh pilihan di bawah ini telah disepakati bersama pemilik proyek:

| Lapisan | Teknologi / Spesifikasi | Lisensi | Catatan Arsitektural |
| :--- | :--- | :--- | :--- |
| **Bahasa** | **C++23** (`CMAKE_CXX_STANDARD 23`, `REQUIRED ON`, `EXTENSIONS OFF`) | — | Memanfaatkan `std::expected`, `std::jthread`, `std::stop_token`, `std::span`, `std::format`, *concepts*, dan *ranges*. |
| **Build System** | **CMake 3.28+ (teruji hingga 4.5.2)** + **Ninja** | BSD-3 | Dikonfigurasi melalui `CMakePresets.json` (Multi-Compiler: **Clang++ 23 MSYS2 UCRT64** dan **MSVC Visual Studio 2026**). Siap dibuka langsung di CLion & Visual Studio. |
| **Manajemen Dependensi** | **CMake `FetchContent`** (versi/tag Git terkunci) | — | *Reproducible build* tanpa wajib setup manajer paket global. |
| **Windowing & Input** | **SDL3** | Zlib | Event input modern, dukungan High-DPI multi-monitor, *clipboard*, *drag-and-drop*, serta portabilitas Windows/Linux/macOS. |
| **Graphics API** | **Vulkan 1.3** (`VK_API_VERSION_1_3`) | Apache-2.0 | Memanfaatkan fitur *core* **Dynamic Rendering** (`vkCmdBeginRendering`) dan **Synchronization2** tanpa kerumitan `VkRenderPass`/`VkFramebuffer` klasik, sekaligus menjaga kompatibilitas GPU lintas-platform yang luas. |
| **UI & Docking Shell** | **Dear ImGui (`docking` branch)** | MIT | Backend `imgui_impl_sdl3` & `imgui_impl_vulkan`. Area editor teks menggunakan *custom draw list* tervirtualisasi untuk latensi minimal. |
| **Mesin Teks & AST Highlight** | **Piece Table C++23 Internal** + **Tree-sitter** (`tree-sitter`, `tree-sitter-c`, `tree-sitter-cpp`) | MIT | Pembukaan file besar instan tanpa menyalin penuh buffer; *syntax highlighting* inkremental berbasis AST yang akurat. |
| **Pengujian & Verifikasi** | **doctest** atau **Catch2 v3** + **CTest** | MIT / BSL-1.0 | *Unit test*, *stress test*, dan *micro-benchmark* *headless* terintegrasi ke CTest. |

> **Catatan Vulkan SDK & Toolchain Lokal (Hasil Audit):**
> - Compiler tersedia: Clang++ `23.1.8` (UCRT64), G++ `16.2.0` (UCRT64), MSVC `14.52.37025` (VS Community 2026).
> - Build tools tersedia: CMake `4.5.2`, Ninja `1.13.2`, Git `2.56.1`.
> - Graphics SDK tersedia: Vulkan SDK `1.4.363.1` (target API aplikasi dikunci ke **Vulkan 1.3**), Windows SDK `10.0.26100.0`.

---

## 3. Diagram Ketergantungan Modul (Strict Dependency DAG)

Arus IDE menggunakan **Directed Acyclic Graph (DAG)** ketat tanpa ketergantungan melingkar (*circular dependency*).

```mermaid
flowchart TD
    app["arus_app (Executable Entry Point)"]
    ui["arus_ui (Divisi 2 — SDL3, Vulkan 1.3, ImGui Shell)"]
    editor["arus_editor (Divisi 3 — Piece Table & Tree-sitter)"]
    build["arus_build (Divisi 4 — CMake & Toolchain)"]
    intel["arus_intel (Divisi 5 — LSP / clangd & AST)"]
    debug["arus_debug (Divisi 6 — DAP Debugger)"]
    profiler["arus_profiler (Divisi 7 — Telemetry & Profiler Core)"]
    core["arus_core (Divisi 1 — Platform, Jobs, VFS, Events)"]
    qa["arus_qa (Divisi 8 — Headless Tests & Benchmarks)"]

    app --> ui
    app --> editor
    app --> core
    app --> profiler
    app -.->|"Tahap 2"| build
    app -.->|"Tahap 3"| intel
    app -.->|"Tahap 4"| debug

    ui --> editor
    ui --> core
    ui --> profiler
    ui -.->|"Tahap 2"| build
    ui -.->|"Tahap 3"| intel
    ui -.->|"Tahap 4"| debug

    editor --> core
    editor --> profiler
    build --> core
    build --> profiler
    intel --> core
    intel --> editor
    intel --> profiler
    debug --> core
    debug --> profiler
    profiler --> core

    qa --> core
    qa --> editor
    qa --> profiler
    qa -.->|"Tahap 2+"| build
    qa -.->|"Tahap 3+"| intel
    qa -.->|"Tahap 4+"| debug
```

### Aturan Emas Arsitektur
1. **Isolasi UI Ketat:** `arus_editor`, `arus_build`, `arus_intel`, `arus_debug`, serta inti `arus_profiler` **dilarang keras** menyertakan header atau menautkan (*link*) ke `arus_ui`, Dear ImGui, SDL3, atau Vulkan.
2. **Aliran Data Searah ke Atas/Samping:** `arus_core` tidak boleh mengetahui keberadaan modul di atasnya. Komunikasi balik dari *backend* ke UI dilakukan melalui *Typed Event Bus* atau antrean pesan *thread-safe*.
3. **Eksekusi Asinkron Wajib:** Seluruh operasi I/O disk, pemindaian direktori proyek, *re-parse* Tree-sitter berukuran besar, kompilasi eksternal, dan protokol LSP/DAP harus dikirim ke *thread pool* `arus_core`. Hasil yang memengaruhi state UI dikirimkan melalui *Main-Thread Dispatch Queue*.
4. **Kompatibilitas Headless QA:** Setiap modul logika (`core`, `editor`, `profiler`, serta modul Tahap 2–4) harus dapat dikompilasi dan diuji di `arus_qa` tanpa membutuhkan konteks GPU atau jendela OS.

---

## 4. Spesifikasi Teknis 8 Modul / Divisi

### Modul 1: `arus_core` (Divisi 1 — Architecture & Core Platform)
- **Status di MVP:** **AKTIF**
- **Namespace:** `arus::core`
- **Tanggung Jawab:**
  - **Async Job System / Thread Pool:** Berbasis `std::jthread` dan `std::stop_token`, mendukung prioritas tugas (*interactive*, *background*, *low*) serta pembatalan bersih saat aplikasi ditutup atau file berubah cepat.
  - **Main-Thread Dispatch Queue (MPSC):** Antrean *multi-producer, single-consumer* untuk mengembalikan hasil kerja *background* ke *UI thread* dengan aman tanpa *data race*.
  - **Typed Event Bus:** Mekanisme *publish/subscribe* bertipe kuat (*compile-time safe*) antar-modul tanpa ketergantungan langsung.
  - **Virtual File System (VFS) & Async Directory Watcher:** Pembacaan/penulisan file atomik, normalisasi jalur lintas-platform (`std::filesystem::path` -> UTF-8 kanonis), pemindaian *file tree* asinkron, serta pemantauan perubahan disk (*debounced*).
  - **Workspace & Settings State:** Pengelolaan konfigurasi proyek dan preferensi pengguna berbasis format deklaratif (JSON/TOML ringan).
  - **Utilitas Dasar & Error Handling:** Helper UTF-8 (validasi, navigasi batas *codepoint*), serta penanganan error eksplisit berbasis `std::expected<T, Error>` tanpa melempar *exception* di jalur panas (*hot path*).

### Modul 2: `arus_ui` (Divisi 2 — UI Shell & Custom Rendering)
- **Status di MVP:** **AKTIF**
- **Namespace:** `arus::ui`
- **Tanggung Jawab:**
  - **Siklus Hidup Jendela SDL3 (High-DPI):** Pembuatan jendela lintas-platform, *DPI scaling* dinamis, *keyboard/mouse/IME input routing*, dan manajemen *clipboard*.
  - **Renderer Vulkan 1.3:** Inisialisasi instance/device dengan validasi opsional di *Debug build*, fitur inti **Vulkan 1.3 Dynamic Rendering** (`vkCmdBeginRendering`) dan **Synchronization2**, pengelolaan *swapchain*, serta *swapchain recreation* yang bersih saat jendela di-*resize* atau diminimalkan.
  - **Dear ImGui Docking Shell:** Tata letak *dockable panels* persisten (`imgui.ini`), tema gelap/terang terpusat dengan tipografi *monospace* tajam (*font atlas* beresolusi DPI native).
  - **Power-Aware Frame Pacing:** Berpindah mulus antara mode hemat daya (*wait-event* saat idle) dan *frame rate* tinggi (60/120+ FPS instan) saat ada input pengguna, animasi, atau pembaruan data asinkron.
  - **Komponen UI MVP:**
    - **Multi-Tab Editor Dock** dengan *custom draw list* untuk rendering kode berkecepatan tinggi, *gutter* nomor baris, dan *scrollbar* halus.
    - **Project File Tree** (menerima snapshot *tree* secara asinkron dari `arus_core`).
    - **Status Bar** (posisi baris/kolom, *encoding*, *line ending*, bahasa aktif, indikator tugas latar, dan ringkasan *frame-time* dari `arus_profiler`).
    - **Command Palette** cepat untuk pencarian perintah & file.

### Modul 3: `arus_editor` (Divisi 3 — Core Editor Engine)
- **Status di MVP:** **AKTIF**
- **Namespace:** `arus::editor`
- **Tanggung Jawab:**
  - **Struktur Data `PieceTable`:**
    - *Immutable Original Buffer* (file asli saat dibuka, siap menggunakan *memory mapping* di tahap optimasi lanjut).
    - *Append-Only Add Buffer* (seluruh teks ketikan baru ditambahkan di akhir tanpa menggeser memori lama).
    - *Piece Descriptor Tree / Balanced Span List* dengan **Line-Offset Index** agar pencarian posisi baris/kolom berjalan dalam $O(\log N)$.
  - **Undo/Redo Transaction History:** Pengelompokan mutasi (*coalescing* ketikan berurutan, pemisahan batas kata/baris) dengan kemampuan membalikkan dan mengulangi grup edit multi-kursor secara atomik.
  - **Model Kursor & Seleksi (*Multi-Cursor Ready*):** Penyimpanan vektor kursor terurut, normalisasi/penggabungan rentang tumpang-tindih (*overlap merging*), navigasi berbasis karakter/kata/baris UTF-8.
  - **Viewport Virtualization:** Antarmuka `get_visible_lines(first_line, count)` memastikan `arus_editor` dan `arus_ui` hanya memproses serta membentuk *span* teks untuk baris yang benar-benar terlihat di layar.
  - **Incremental Syntax Highlighting (Tree-sitter C/C++):**
    - Pengelolaan pointer C `TSParser*` dan `TSTree*` dengan pembungkus RAII ketat.
    - Sinkronisasi mutasi inkremental melalui `ts_tree_edit` sebelum *re-parse* parsial.
    - Ekstraksi *token highlight spans* hanya untuk rentang baris *viewport* yang sedang aktif.
    - Deteksi bahasa awal berdasarkan ekstensi file (`.c`, `.h`, `.cpp`, `.hpp`, `.cc`, `.cxx`, `.hh`, `.inl`, dll.).

### Modul 4: `arus_build` (Divisi 4 — Build System & Toolchain)
- **Status di MVP:** *Standby — Tahap 2*
- **Namespace:** `arus::build`
- **Kontrak Masa Depan:**
  - Integrasi native **CMake File API** dan pembacaan `CMakePresets.json` (mendukung Ninja, MSVC, Clang, GCC/MinGW).
  - *Process Runner* asinkron berbasis ConPTY (Windows) / PTY/Pipe (POSIX) untuk eksekusi build, *run target*, dan panel terminal terintegrasi.
  - Pembangkitan dan pemantauan otomatis `compile_commands.json` untuk menyuplai `arus_intel`.
  - Parser output diagnostik kompiler (MSVC, Clang, GCC) menjadi daftar error/warning terstruktur yang dapat diklik untuk melompat ke baris kode.

### Modul 5: `arus_intel` (Divisi 5 — LSP & AST Intelligence)
- **Status di MVP:** *Standby — Tahap 3*
- **Namespace:** `arus::intel`
- **Kontrak Masa Depan:**
  - Klien **JSON-RPC 2.0** asinkron melalui stdio/pipe untuk `clangd`.
  - Sinkronisasi dokumen inkremental (`textDocument/didOpen`, `didChange` dari delta `PieceTable`, `didClose`).
  - Layanan *autocomplete*, *signature help*, *hover*, *go-to-definition*, *find references*, *diagnostics*, *inlay hints*, *code actions*, dan *semantic tokens*.
  - Indeks simbol lokal ringan untuk navigasi proyek cepat saat `clangd` masih melakukan pemanasan indeks.

### Modul 6: `arus_debug` (Divisi 6 — Visual Debugger)
- **Status di MVP:** *Standby — Tahap 4*
- **Namespace:** `arus::debug`
- **Kontrak Masa Depan:**
  - Klien **Debug Adapter Protocol (DAP)** asinkron untuk `lldb-dap`, `gdb` (mode DAP/MI adapter), dan debugger Windows.
  - Manajemen *breakpoint* (baris, kondisional, *logpoint*) yang ikut bergeser mengikuti mutasi `PieceTable`.
  - Model *thread*, *call stack*, *variables*, *watch expressions*, *evaluate console*, serta *memory & disassembly view*.

### Modul 7: `arus_profiler` (Divisi 7 — Native Profiler)
- **Status di MVP:** **Self-Telemetry Ringan (AKTIF)**; *UI & Profiler Penuh di Tahap 5*
- **Namespace:** `arus::profiler`
- **Ruang Lingkup MVP (Self-Telemetry):**
  - Header ringan tanpa beban eksternal (`telemetry.hpp`) dengan makro `ARUS_PROFILE_SCOPE(name)` dan `ARUS_PROFILE_FRAME()`.
  - Penyimpanan sampel menggunakan *per-thread lock-free ring buffer* sehingga pencatatan waktu tidak memicu alokasi memori dinamis (*zero-alloc hot path*).
  - Mengukur waktu *frame* Vulkan/ImGui, latensi operasi `PieceTable`, waktu *re-parse* Tree-sitter, serta durasi tugas *background*.
- **Ruang Lingkup Tahap 5 (Native Profiler Penuh):**
  - *CPU Sampling Profiler* (integrasi ETW di Windows, `perf` / *sampling* di Linux).
  - *Memory Allocation Tracker* untuk proses target yang dijalankan dari IDE.
  - Visualisasi **Flamegraph & Timeline interaktif** langsung di panel Dear ImGui *custom draw list*.
  - Importer dan visualizer **`-ftime-trace` Clang** / waktu kompilasi per *translation unit* dari `arus_build`.

### Modul 8: `arus_qa` (Divisi 8 — QA, Benchmark & Verification)
- **Status di MVP:** **AKTIF**
- **Namespace:** — (Suite *executable* pengujian di `tests/`)
- **Tanggung Jawab:**
  - *Unit test* menyeluruh untuk `arus_core` (thread pool, MPSC queue, event bus, UTF-8, VFS) dan `arus_editor` (invariant `PieceTable`, batas UTF-8, *line index*, *undo/redo coalescing*, *multi-cursor*, *incremental Tree-sitter edit*).
  - *Stress test* ribuan mutasi acak pada `PieceTable` dengan pembanding *reference string* (*differential fuzzing* sederhana).
  - *Micro-benchmark* otomatis terhadap anggaran performa MVP.
  - Verifikasi kompilasi bersih tanpa *warning* penting pada kedua preset (`Clang++ 23 UCRT64` dan `MSVC VS 2026`), termasuk kesiapan *Sanitizers* (ASan/UBSan).

### Anggaran Kinerja (*Performance Budgets*) MVP

| Metrik | Target Anggaran | Sumber Pengukuran |
| :--- | :--- | :--- |
| Latensi mutasi buffer ketikan (`PieceTable::insert/erase`) | `< 0.2 ms` (p99) | `arus_qa` benchmark & `arus_profiler` |
| Waktu *frame* render UI (`120 Hz`) | `< 8.3 ms` (target ideal `< 4 ms`) | `ARUS_PROFILE_FRAME()` |
| Pembukaan file sumber besar (100k+ baris) | Instan (tanpa *copy* penuh berulang, render *viewport* saja) | `arus_qa` & `arus_profiler` |
| Responsivitas *UI thread* saat scan proyek besar | `0 ms` *blocking* (asinkron penuh di `arus_core`) | Verifikasi arsitektur & telemetri |

---

## 5. Tata Letak Direktori Target

Struktur ini adalah cetak biru yang akan dibangun pada tahap implementasi berikutnya (belum dibuat pada Langkah 1A):

```text
arus/
├── AGENTS.md                  # Piagam Orkestrator & 8 Divisi Agen
├── CMakeLists.txt             # Root build script CMake (C++23, DAG targets)
├── CMakePresets.json          # Preset Ninja untuk Clang++ 23 UCRT64 & MSVC VS 2026
├── LICENSE                    # Apache License 2.0
├── cmake/                     # Modul CMake (Dependencies/FetchContent, CompilerWarnings)
├── docs/
│   └── ARCHITECTURE.md        # Dokumen ini
├── src/
│   ├── core/                  # Divisi 1: arus_core
│   ├── profiler/              # Divisi 7: arus_profiler (telemetry.hpp di MVP)
│   ├── editor/                # Divisi 3: arus_editor (PieceTable + Tree-sitter)
│   ├── ui/                    # Divisi 2: arus_ui (SDL3 + Vulkan 1.3 + ImGui Docking)
│   ├── build/                 # Divisi 4: arus_build (Standby — Tahap 2)
│   ├── intel/                 # Divisi 5: arus_intel (Standby — Tahap 3)
│   ├── debug/                 # Divisi 6: arus_debug (Standby — Tahap 4)
│   └── app/                   # Entry point executable arus_app (Divisi 2)
└── tests/                     # Divisi 8: Unit tests, stress tests, micro-benchmarks
```

---

## 6. Peta Jalan 5 Fase (*Roadmap*)

| Fase | Nama Fase | Divisi Aktif | Deliverable Utama |
| :--- | :--- | :--- | :--- |
| **Fase 1 (MVP)** | Fondasi, Shell & Core Editor | 1, 2, 3, 7 (telemetri), 8 | `CMakePresets.json` (Clang 23 & MSVC), jendela SDL3 + Vulkan 1.3 + ImGui Docking, Project File Tree asinkron, Multi-Tab, `PieceTable` + *Undo/Redo* + *Syntax Highlighting* Tree-sitter C/C++, telemetri frame-time, serta *unit test* hijau di CTest. |
| **Fase 2** | Build System & Toolchain | + Divisi 4 | Integrasi CMake File API & Presets, *build/run* asinkron, panel terminal terintegrasi, `compile_commands.json`, dan daftar diagnostik klik-ke-baris. |
| **Fase 3** | Code Intelligence (LSP/AST) | + Divisi 5 | Klien `clangd` JSON-RPC 2.0 asinkron, *autocomplete*, *go-to-definition*, *hover*, *diagnostics* *inline*, dan *inlay hints*. |
| **Fase 4** | Visual Debugger (DAP) | + Divisi 6 | Klien DAP (`lldb-dap`/GDB), *breakpoints* di *gutter*, *call stack*, *watch/locals*, *memory & disassembly view*. |
| **Fase 5** | Native Profiler Penuh & Polish | + Divisi 7 (penuh) | CPU/Memory *sampling profiler* (ETW/native), *Flamegraph* interaktif di ImGui, *build time analyzer* (`-ftime-trace`), serta pengerasan lintas-platform (Linux & macOS). |
