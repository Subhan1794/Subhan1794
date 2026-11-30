<div align="center">

# Hi, I'm Muhammad Subhan 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=58A6FF&width=435&lines=Security+Researcher;Memory-Safety+Bug+Hunter;Android+%26+Chromium;Open-Source+Contributor)](https://git.io/typing-svg)

**Security Researcher · Memory-Safety Bug Hunter · Open-Source Contributor**

🎓 Cybersecurity Student · 📍 Lahore, Pakistan

*Hunting memory-safety bugs in Android, Chromium & open-source C/C++ — and fixing them upstream.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Subhan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-subhan-28a638327)
[![Email](https://img.shields.io/badge/Email-subhanashfaq66%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:subhanashfaq66@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Subhan1794-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Subhan1794)

</div>

```c
#include <stdint.h>

struct MuhammadSubhan {
    const char *focus  = "memory safety";
    const char *status = "cybersecurity student";
    const char *based  = "Lahore, Pakistan";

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

- 🔒 Reporter on published GitHub Security Advisories for **lha** — [GHSA-x4qf-5wxg-8xx4](https://github.com/advisories/GHSA-x4qf-5wxg-8xx4), [GHSA-xw8c-3944-g3rw](https://github.com/advisories/GHSA-xw8c-3944-g3rw), [GHSA-67fx-fwj5-6973](https://github.com/advisories/GHSA-67fx-fwj5-6973)
- 🐛 Reported **libzip #664** — fixed and merged in [PR #665](https://github.com/nih-at/libzip/pull/665)
- 🔧 Upstream fixes merged — [google/highway #3466](https://github.com/google/highway/pull/3466), [google/gemma.cpp #1062](https://github.com/google/gemma.cpp/pull/1062), Filament fixes
- 📦 Fix PRs open upstream — [protocolbuffers/protobuf #31866](https://github.com/protocolbuffers/protobuf/pull/31866) & [#31867](https://github.com/protocolbuffers/protobuf/pull/31867), [google-gemini/gemini-cli #30475](https://github.com/google-gemini/gemini-cli/pull/30475)

### 📦 Recent libzip fixes

<div align="center">

[![Upstream fixes — nih-at/libzip](https://img.shields.io/badge/UPSTREAM%20FIXES-nih--at%2Flibzip-00E676?style=for-the-badge&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pulls?q=is%3Apr+author%3ASubhan1794)
[![3 merged • 1 open](https://img.shields.io/badge/3%20merged%20%E2%80%A2%201%20open-00E5FF?style=flat-square&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pulls?q=is%3Apr+author%3ASubhan1794)

</div>

> `// upstream patches — status verified live on GitHub, 30 Nov 2026`

[![PR #672 — NULL check in zip-source-window seek handler](https://img.shields.io/badge/PR%20%23672-NULL%20check%20in%20zip--source--window%20seek%20handler-00E676?style=for-the-badge&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pull/672) — Fixes [#669](https://github.com/nih-at/libzip/issues/669) — ![status: Merged](https://img.shields.io/badge/status-Merged-00E676?style=flat-square) **Merged**

[![PR #673 — Reject odd-length hex in ziptool decode-filename](https://img.shields.io/badge/PR%20%23673-Reject%20odd--length%20hex%20in%20ziptool%20decode--filename-00E5FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pull/673) — Fixes [#670](https://github.com/nih-at/libzip/issues/670) — ![status: Merged](https://img.shields.io/badge/status-Merged-00E676?style=flat-square) **Merged**

[![PR #674 — Free Winzip AES context and buffer on reopen](https://img.shields.io/badge/PR%20%23674-Free%20Winzip%20AES%20context%20and%20buffer%20on%20reopen-00E5FF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pull/674) — Fixes [#671](https://github.com/nih-at/libzip/issues/671) — ![status: Open](https://img.shields.io/badge/status-Open-FFAB00?style=flat-square) **Open**

[![PR #665 — Mark newly added entries deleted when unchanged](https://img.shields.io/badge/PR%20%23665-Mark%20newly%20added%20entries%20deleted%20when%20unchanged-00E676?style=for-the-badge&logo=github&logoColor=black)](https://github.com/nih-at/libzip/pull/665) — chiliec's fix PR for my issue [#664](https://github.com/nih-at/libzip/issues/664) — Fixes [#664](https://github.com/nih-at/libzip/issues/664) — ![status: Merged](https://img.shields.io/badge/status-Merged-00E676?style=flat-square) **Merged**

### 🛠 Tech I work with

| Area | Tools |
| --- | --- |
| **Android** | AOSP, NDK, ASan, UBSan, HWASan, Binder, SurfaceFlinger |
| **C / C++** | Memory safety, fuzzing, sanitizers, code review |
| **Chromium** | Renderer, Mojo/IPC, Chrome VRP |
| **Workflow** | Git, GitHub Actions, PoC harnesses |

### 📊 GitHub Stats

<div align="center">

![Subhan's GitHub stats](https://github-readme-stats.vercel.app/api?username=Subhan1794&show_icons=true&theme=dark&hide_border=true&count_private=true)
![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=Subhan1794&theme=dark&hide_border=true)

</div>

---

<div align="center">

*Every bug verified twice. Every fix filed upstream.* 🔒

</div>
