# Hi, I'm Muhammad Subhan 👋

**Security Researcher · Memory-Safety Bug Hunter · Open-Source Contributor**

*Hunting memory-safety bugs in Android, Chromium & open-source C/C++ — and fixing them upstream.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Subhan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-subhan-28a638327)
[![HackerOne](https://img.shields.io/badge/HackerOne-7virusbaba7-494649?style=flat-square&logo=hackerone&logoColor=white)](https://hackerone.com/7virusbaba7)
[![GitHub](https://img.shields.io/badge/GitHub-Subhan1794-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Subhan1794)

```c
#include <stdint.h>

struct MuhammadSubhan {
    const char *focus = "memory safety";

    const char *targets[3] = {
        "Android (AOSP)",
        "Chromium",
        "Open-source C/C++",
    };

    const char *tools[6] = {
        "ASan", "UBSan", "HWASan",
        "Fuzzing", "Code review", "PoC",
    };

    bool files_reports  = true;  /* verified bugs only, never static-only */
    bool fixes_upstream = true;  /* issue first, then the fix PR (Fixes #N) */
};
```

### 🔍 What I do

- Hunt memory-safety bugs — OOB read/write, use-after-free, integer overflow, DoS — in Android native code, Chromium, and OSS C/C++ libraries
- Verify every finding twice, with ASan/UBSan proof — no static-only claims, no fake proof
- File the issue, then open the fix PR myself, so the fix actually lands upstream

### 🏆 Highlights

- 🔒 Reporter on published GitHub Security Advisories for **lha** — GHSA-x4qf-5wxg-8xx4, GHSA-xw8c-3944-g3rw, GHSA-67fx-fwj5-6973
- 🐛 Reported **libzip #664** — fixed and merged in PR #665
- 🔧 Upstream fixes merged — **google/highway #3466**, **google/gemma.cpp #1062**, Filament fixes
- 📦 Fix PRs open upstream — **protocolbuffers/protobuf**, **google-gemini/gemini-cli**

### 🛠 Tech I work with

| Area | Tools |
| --- | --- |
| **Android** | AOSP, NDK, ASan, UBSan, HWASan, Binder, SurfaceFlinger |
| **C / C++** | Memory safety, fuzzing, sanitizers, code review |
| **Chromium** | Renderer, Mojo/IPC, Chrome VRP |
| **Workflow** | Git, GitHub Actions, PoC harnesses |

### 📊 GitHub Stats

![Subhan's GitHub stats](https://github-readme-stats.vercel.app/api?username=Subhan1794&show_icons=true&theme=dark)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Subhan1794&layout=compact&theme=dark)
