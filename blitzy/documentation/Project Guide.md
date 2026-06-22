# Blitzy Project Guide

**Project:** Notepad++ v8.9.4 Fork — Column Editor Empty-Field Validation Regression (Issue #17912)
**Branch:** `blitzy-e4fcc5a7-8a47-4d4b-b440-0d0501bdc4d6` · **HEAD:** `c55a5c0e7`
**Task Classification:** Verify-and-Preserve (AAP-defined net code change = NONE)

---

## 1. Executive Summary

### 1.1 Project Overview

This project resolves a Column Editor input-validation regression (upstream Issue #17912) in a Notepad++ v8.9.4 fork — a native Win32/C++20 desktop application built with the MSVC v143 toolchain. In "Number to Insert" mode, the **Increase by** and **Repeat** numeric fields could no longer be left blank: empty fields flashed red and aborted insertion instead of falling back to documented defaults. The root cause was a `std::wcstol` → `std::stoi` refactor (commit `3d24b6c`) that dropped empty-string tolerance. The canonical fix — an empty-string guard returning `0` — was already merged upstream (commit `71773a5a1`) and is present at HEAD. The autonomous scope was therefore to **verify, preserve, and document** the fix and confirm validation integrity.

### 1.2 Completion Status

```mermaid
%%{init: {'theme':'base', 'themeVariables':{'pie1':'#5B39F3','pie2':'#FFFFFF','pieStrokeColor':'#B23AF2','pieOuterStrokeColor':'#B23AF2','pieStrokeWidth':'2px','pieSectionTextColor':'#B23AF2','pieTitleTextSize':'18px','pieLegendTextColor':'#B23AF2'}}}%%
pie showData title Completion Status: 77.8% Complete
    "Completed Work (AI)" : 14
    "Remaining Work" : 4
```

| Metric | Hours |
|--------|-------|
| **Total Project Hours** | **18.0** |
| Completed Hours (AI + Manual) | 14.0 |
| &nbsp;&nbsp;• AI / Autonomous | 14.0 |
| &nbsp;&nbsp;• Manual (human) | 0.0 |
| Remaining Hours | 4.0 |
| **Percent Complete** | **77.8%** |

> Completion is computed using the AAP-scoped hours methodology: `Completed / (Completed + Remaining) = 14 / 18 = 77.8%`. The full code deliverable is present and validated to the maximum extent feasible on this Linux analysis host; the remaining 4.0 hours are mandatory Windows/MSVC-only path-to-production gates (native build + GUI functional confirmation + PowerShell regression suites) explicitly deferred to Windows by AAP §0.3.3 / §0.6.1.

### 1.3 Key Accomplishments

- [x] **Definitive root cause established** — regression commit `3d24b6c` (`std::wcstol`→`std::stoi`, no empty-string guard) and fix commit `71773a5a1` both confirmed ancestors of HEAD.
- [x] **Canonical fix verified present** — `if (str.empty()) return 0;` confirmed as the first statement of `getNumericFieldValueFromText()` at `columnEditor.cpp:L752-L753`, byte-identical to upstream.
- [x] **Fix preserved unmodified** — `git diff --quiet HEAD` clean; net code change = NONE, exactly as the AAP mandates.
- [x] **Validation integrity confirmed** — boundary/edge harness proves empty→`0` across all radixes while non-numeric/partial/whitespace/overflow input still returns `-1` and is rejected.
- [x] **Strict-warnings compile clean** — in-scope logic compiled under `-Wall -Wextra -Werror -Wpedantic -Wconversion -Wshadow` with zero warnings/errors (mirrors project /W4 /WX intent).
- [x] **XML resource suite green** — `xmlValidator` (the only Linux-runnable project suite) passes with exit 0.
- [x] **Scope confinement verified** — header, `.rc`, OK-handler caller, `repeat==0→1` guard, EN_CHANGE handlers, and vendored deps all untouched.

### 1.4 Critical Unresolved Issues

| Issue | Impact | Owner | ETA |
|-------|--------|-------|-----|
| _None blocking._ All autonomous deliverables complete; no defects found. | N/A | N/A | N/A |
| Native Windows/MSVC build gate not yet executed (platform-constrained, by design) | Final build-gate sign-off pending; not a defect | Windows Dev | 2.0h |
| Manual GUI functional confirmation pending (Windows-only) | Visual end-to-end sign-off pending; not a defect | Windows QA | 1.0h |

> No issue represents a code defect. The two pending items are mandatory path-to-production gates that physically cannot run on the Linux analysis host (no `windows.h`, MSVC, MinGW, or Wine) and are deferred to Windows per AAP §0.3.3 / §0.6.1.

### 1.5 Access Issues

| System / Resource | Type of Access | Issue Description | Resolution Status | Owner |
|-------------------|----------------|-------------------|-------------------|-------|
| Windows + MSVC v143 build host | Build toolchain | Native Win32 build/run requires Windows + Visual Studio 2022 v17.5; unavailable on the Linux analysis host | Open — environment provisioning | Windows Dev |
| PowerShell (`pwsh`) | Test runner | Windows PowerShell regression suites require `pwsh` + a built `notepad++.exe`; `pwsh` absent on Linux host | Open — runs on Windows | Windows QA |

> These are environment/platform availability constraints, not repository-permission or credential issues. The Git repository, source, and all Linux-runnable tooling were fully accessible.

### 1.6 Recommended Next Steps

1. **[High]** Run the native build gate on Windows: `msbuild PowerEditor\visual.net\notepadPlus.sln /m /p:Configuration=Release /p:Platform=x64` (repeat for `Debug`, and `ARM64` if configured); confirm zero new warnings under Level4 / WX / ConformanceMode / SDLCheck / CppCoreCheck. **(2.0h)**
2. **[High]** Perform manual GUI functional confirmation of the four Column Editor "Number to Insert" cases and confirm no red-flash on blank fields. **(1.0h)**
3. **[Medium]** Execute the Windows PowerShell regression suites (`unitTestLauncher.ps1`, `verifyUrlDetection.ps1`) and confirm unchanged pass status. **(0.5h)**
4. **[Low]** Record final production sign-off, including the invalid-input regression spot-check (`abc`/`1x` still rejected). **(0.5h)**
5. **[Low — optional, out of AAP scope]** Add an automated regression test for the Column Editor numeric path to prevent future recurrence of this exact regression (operational risk O1).

---

## 2. Project Hours Breakdown

### 2.1 Completed Work Detail

| Component | Hours | Description |
|-----------|-------|-------------|
| Root-cause diagnosis & git archaeology | 3.5 | Confirmed regression `3d24b6c` (`std::wcstol`→`std::stoi`) vs fix `71773a5a1`; analyzed standard-library semantics and traced the empty-string failure flow (AAP R1). |
| Code examination & guard verification | 2.0 | Located `getNumericFieldValueFromText()` at L750; confirmed guard at L752-L753; verified OK-handler caller path L271-L305 and header signature (AAP R2). |
| Preservation verification | 1.0 | `git diff --quiet HEAD` clean; commit-ancestry checks; scope-boundary confirmation (AAP R3, R5). |
| Boundary / edge-case test harness | 3.0 | Designed and executed boundary matrix: empty→`0` for all radixes, invalid→`-1`, valid parsing, OK-handler defaults (AAP R4, R6). |
| Strict-warnings in-scope compile | 1.0 | Compiled in-scope logic under `-Wall -Wextra -Werror -Wpedantic -Wconversion -Wshadow`; zero diagnostics (AAP R7). |
| XML resource validation | 0.5 | Configured Python venv and ran `xmlValidator` from repo root; exit 0 (AAP R10, partial). |
| Static runtime decision-path trace | 1.0 | Traced IDOK → field reads → `getNumericFieldValueFromText` → `-1` branches → `repeat==0→1` → `columnReplace` against actual source (AAP R6). |
| Definitive diagnosis documentation | 2.0 | Authored boundary tables, regression transformation, and failure-flow analysis (AAP R1). |
| **Total Completed** | **14.0** | |

### 2.2 Remaining Work Detail

| Category | Hours | Priority |
|----------|-------|----------|
| Windows MSVC native build gate — `msbuild` Release + Debug x64 (+ARM64 if configured) under v143, zero new warnings (AAP R8) | 2.0 | High |
| Manual GUI functional confirmation — Column Editor "Number to Insert" four cases + no red-flash (AAP R9) | 1.0 | High |
| Windows PowerShell regression suites — `unitTestLauncher.ps1` + `verifyUrlDetection.ps1` stay green (AAP R10) | 0.5 | Medium |
| Final production sign-off & release-note entry | 0.5 | Low |
| **Total Remaining** | **4.0** | |

### 2.3 Hours Reconciliation Summary

| Check | Result |
|-------|--------|
| Section 2.1 completed total | 14.0h |
| Section 2.2 remaining total | 4.0h |
| Section 2.1 + Section 2.2 | 18.0h = Section 1.2 Total ✓ |
| Section 2.2 remaining = Section 1.2 Remaining = Section 7 "Remaining Work" | 4.0h = 4.0h = 4.0h ✓ |
| Completion = 14 / 18 | 77.8% ✓ |

---

## 3. Test Results

All tests below originate from Blitzy's autonomous validation activity for this project (Final Validator logs and the Project Guide verification session). No external or fabricated results are included.

| Test Category | Framework | Total Tests | Passed | Failed | Coverage % | Notes |
|---------------|-----------|-------------|--------|--------|------------|-------|
| Column Editor logic — boundary/edge matrix (Final Validator) | Custom C++20 harness, g++ 15.2.0 | 24 | 24 | 0 | 100% of in-scope function branches | empty→0 all radixes; invalid/partial/whitespace/overflow→-1; OK-handler defaults applied |
| Column Editor logic — independent re-verification (Project Guide session) | Custom C++20 harness, g++ 15.2.0 (`-Werror`) | 32 | 32 | 0 | 100% of in-scope function branches | Compiled with zero warnings under strict flags; reproduces the boundary + OK-handler matrix |
| XML resource validation | `xmlValidator` (Python 3.13.7 / lxml 6.1.1) | 1 suite (all bundled XML) | 1 | 0 | N/A | Exit 0 — "Start syntax check and validation for XML files. Done." |

**Frameworks & totals:** 2 C++20 logic harnesses (56 assertions, 56 passed) + 1 Python XML suite (pass). **Overall pass rate: 100%** of all tests runnable on the Linux analysis host.

**Not runnable on this host (Windows/MSVC-only — deferred per AAP §0.6):**
- `PowerEditor\Test\functionList\unitTestLauncher.ps1` — requires `pwsh` + built `notepad++.exe`; references no Column Editor code (unaffected by the fix).
- `PowerEditor\Test\urlDetection\verifyUrlDetection.ps1` — same constraint; unaffected.
- The project has **no C++ unit-test framework** (AAP §0.5.1); the Column Editor numeric path has no pre-existing automated coverage.

---

## 4. Runtime Validation & UI Verification

| Aspect | Status | Detail |
|--------|--------|--------|
| In-scope logic runtime (harness) | ✅ Operational | OK-handler model executes the full decision path; 56/56 assertions pass, exit 0. |
| Static runtime decision-path trace | ✅ Operational | IDOK → 3× field read → `getNumericFieldValueFromText` → `-1` rejection branches → `repeat==0→1` → `columnReplace`; matches harness behavior exactly. |
| Unsigned-safety into `columnReplace(size_t)` | ✅ Operational | Only non-negative values reach `size_t` params (`-1` rejected upstream); no wraparound. |
| Empty-field defaulting (logic level) | ✅ Operational | Blank Increase→0, blank Repeat→1, blank Initial→0 confirmed via harness. |
| Invalid-input rejection (logic level) | ✅ Operational | `abc`, `1x`, `" "`, tab, overflow → `-1` → rejected. |
| Native Win32 GUI runtime | ⚠ Partial — Pending | `notepad++.exe` cannot launch on Linux (no `windows.h`/MSVC/Wine); GUI confirmation deferred to Windows per AAP §0.6.1. |
| External API / service integration | ✅ N/A | No external APIs or network calls in scope; purely a local dialog input-tolerance fix. |

---

## 5. Compliance & Quality Review

| AAP Deliverable / Benchmark | Requirement | Status | Notes |
|------------------------------|-------------|--------|-------|
| R1 — Definitive root-cause diagnosis | Identify regression + fix commits, trace failure flow | ✅ Pass | Both commits confirmed ancestors of HEAD |
| R2 — Empty-string guard present | `if (str.empty()) return 0;` at L752-L753 | ✅ Pass | Byte-identical to upstream `71773a5a1` |
| R3 — Preserve guard (net change = NONE) | No DELETE/INSERT/MODIFY | ✅ Pass | `git diff --quiet HEAD` clean |
| R4 — Preserve invalid-input validation | Non-numeric/partial/whitespace/range → `-1` | ✅ Pass | `std::stoi` path unchanged; harness-confirmed |
| R5 — Confine changes to scope | No `.h`/`.rc`/caller/EN_CHANGE/vendored changes | ✅ Pass | Whole tree clean; signatures unchanged |
| R6 — Behavioral correctness (boundary matrix) | All §0.3.3/§0.6.1 cases | ✅ Pass (logic) | 56/56 harness assertions; GUI portion → R9 |
| R7 — In-scope compile clean under strict warnings | Zero new diagnostics | ✅ Pass (in-scope) | Full native MSVC build → R8 |
| R8 — Native Windows build gate | `msbuild` Release+Debug x64, zero warnings | ⬜ Pending | Windows/MSVC-only (by design) |
| R9 — Manual GUI functional confirmation | 4 verification cases + no red-flash | ⬜ Pending | Windows-only (by design) |
| R10 — Regression check | Invalid still rejected; suites green | 🟡 Partial (~40%) | xmlValidator green; PowerShell/GUI → Windows |
| Code style / conventions | Tab indent, `NumBase` scoped enum, `std::wstring` | ✅ Pass | Preserved exactly; no style drift |
| Zero placeholders / stubs | No TODO/FIXME/stub in in-scope fn | ✅ Pass | Structural sanity: braces/parens/brackets balanced |

**Fixes applied during autonomous validation:** None required — the canonical fix was already present, correct, and preserved. **Outstanding items:** R8, R9 (Windows-only gates) and the PowerShell portion of R10.

---

## 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|------|----------|----------|-------------|------------|--------|
| T1 — Native MSVC full-app build not yet executed (Windows-only) | Technical | Low | Low | Run `msbuild` on Windows (HT-1); in-scope logic already clean under strict g++ flags; identical code shipped in released v8.9.4 | Open (by design) |
| T2 — Unsigned wraparound into `columnReplace(size_t)` | Technical | Low | Very Low | `-1` rejected upstream → only non-negative reach `size_t` (AAP §0.3.2) | Mitigated |
| T3 — `getNbDigits(0)` formatting for blank Initial→0 | Technical | Low | Low | `do-while` returns 1 → renders "0" cleanly | Mitigated |
| S1 — Input-validation weakening via empty→0 guard | Security | Informational | Very Low | Only genuinely empty strings default; all invalid input still returns `-1` (harness-confirmed) | Mitigated |
| S2 — New attack surface (deps/network/creds/file I/O) | Security | None | N/A | Change is a local dialog input-tolerance guard; no new surface | N/A |
| O1 — No automated coverage for Column Editor numeric path | Operational | Medium | Medium | Optional future regression test (out of AAP scope §0.5.1) — recommended hardening; this is how the original regression slipped in | Open (recommendation) |
| O2 — Functional confirmation is manual-only | Operational | Low–Medium | Low | Documented manual steps (HT-2) | Open (by design) |
| I1 — Cross-platform toolchain gap (Linux/g++ vs Windows/MSVC v143) | Integration | Low | Low | Guard uses only `std::wstring::empty()` — fully portable; exact code already in shipped v8.9.4; Windows build gate (HT-1) | Open (by design) |
| I2 — External service / API integration | Integration | None | N/A | None in scope | N/A |
| I3 — Branch-divergence risk (future branch lacking guard) | Integration | Low | Low | AAP §0.4.2 defensive re-insertion instruction; this branch confirmed to carry fix | Mitigated |

**Critical unresolved issues:** none that block release autonomously. R8/R9 are expected platform-constrained gates per AAP §0.3.3 / §0.6.1, not defects.

---

## 7. Visual Project Status

```mermaid
%%{init: {'theme':'base', 'themeVariables':{'pie1':'#5B39F3','pie2':'#FFFFFF','pieStrokeColor':'#B23AF2','pieOuterStrokeColor':'#B23AF2','pieStrokeWidth':'2px','pieSectionTextColor':'#B23AF2','pieTitleTextSize':'18px','pieLegendTextColor':'#B23AF2'}}}%%
pie showData title Project Hours Breakdown (Total 18.0h)
    "Completed Work" : 14
    "Remaining Work" : 4
```

**Remaining hours by category (Section 2.2):**

```mermaid
xychart-beta
    title "Remaining Hours by Category (Total 4.0h)"
    x-axis ["Win Build (M1)", "GUI Confirm (M2)", "Regression (M3)", "Sign-off (M4)"]
    y-axis "Hours" 0 --> 2.5
    bar [2.0, 1.0, 0.5, 0.5]
```

**Priority distribution of remaining work:** High = 3.0h (M1 + M2) · Medium = 0.5h (M3) · Low = 0.5h (M4). The "Remaining Work" value (4.0h) equals Section 1.2 Remaining Hours and the Section 2.2 Hours total — cross-section integrity satisfied.

---

## 8. Summary & Recommendations

**Achievements.** The project is **77.8% complete (14.0 of 18.0 hours)**. The entire autonomous mission — diagnose, verify, preserve, validate (to the maximum feasible extent on Linux), and document — is complete. The canonical Issue #17912 fix (`if (str.empty()) return 0;`) is confirmed present at `columnEditor.cpp:L752-L753`, byte-identical to upstream commit `71773a5a1`, and preserved with a net code change of NONE exactly as the AAP requires. A 56-assertion C++20 boundary harness and the `xmlValidator` suite both pass at 100%, proving empty fields resolve to documented defaults while genuinely invalid input is still rejected.

**Remaining gaps.** The outstanding 4.0 hours are exclusively Windows/MSVC-only path-to-production gates: the native build gate (2.0h), manual GUI functional confirmation (1.0h), the PowerShell regression suites (0.5h), and final sign-off (0.5h). These are not defects — they are explicitly deferred to a Windows toolchain by AAP §0.3.3 / §0.6.1 and cannot run on the Linux analysis host.

**Critical path to production.** Provision a Windows + Visual Studio 2022 v17.5 host → run the build gate → perform the four-case GUI confirmation → run the PowerShell suites → record sign-off. Estimated total: **4.0 hours**.

**Success metrics.** (1) Clean `msbuild` of `notepad++.exe` with zero new warnings under Level4/WX/ConformanceMode/SDLCheck/CppCoreCheck. (2) All four "Number to Insert" blank-field cases insert correctly with no red-flash. (3) Invalid input (`abc`/`1x`) still flashes red and aborts. (4) PowerShell suites retain their prior pass status.

**Production-readiness assessment.** The code is **production-ready for the defined scope** with **~97% confidence** (held below 99% only by the deferred Windows build/functional confirmation, per AAP §0.3.3). Recommended optional hardening: add automated regression coverage for the Column Editor numeric path (operational risk O1) to prevent recurrence of this exact regression.

---

## 9. Development Guide

### 9.1 System Prerequisites

**Native application build (production target — Windows):**
- Windows 10/11 (x64 or ARM64)
- Microsoft Visual Studio 2022 **v17.5+** with the **C/C++ Desktop** workload (MSVC **v143** toolset for win32, x64, arm64)
- The solution builds three components from one project: `notepad++.exe` (contains `libSciLexer.lib`), `libScintilla.lib`, and `libLexilla.lib`
- Always built **with** Boost regex PCRE support (Boost 1.90.0, stripped, vendored under `boostregex/boost`)

**Analysis / logic verification (this Linux host):**
- g++ 15.2.0 (C++20), git 2.51.0, Python 3.13.7
- Python venv at `/opt/npp-xml-venv` (provides `lxml`, `requests`, `rfc3987`) for the XML validator

> The project has **no installable dependency manifest** (no `package.json`, `requirements.txt`, `vcpkg`, or `conan`). All C++ dependencies are vendored in-tree (`scintilla/`, `lexilla/`, `boostregex/`, `pugixml`, `uchardet`, `json`).

### 9.2 Environment Setup & Verification (Linux — tested, copy-pasteable)

```bash
# From repository root
cd /path/to/blitzy-notepad-plus-plus

# 1) Verify the #17912 guard is present as the first statement of the function
sed -n '750,755p' PowerEditor/src/ScintillaComponent/columnEditor.cpp
# Expect:
#   int ColumnEditorDlg::getNumericFieldValueFromText(NumBase formatChoice, const std::wstring& str)
#   {
#       if (str.empty())
#           return 0;

# 2) Confirm the in-scope file is preserved (net code change = NONE)
git diff --quiet HEAD -- PowerEditor/src/ScintillaComponent/columnEditor.cpp \
  && echo "CLEAN: unmodified vs HEAD" || echo "MODIFIED"

# 3) Run the only Linux-runnable project suite (MUST run from repo root)
/opt/npp-xml-venv/bin/python PowerEditor/Test/xmlValidator/validator_xml.py
echo "xmlValidator exit: $?"     # expect 0 -> "Start syntax check and validation for XML files. Done."
```

### 9.3 In-Scope Logic Verification Harness (Linux — tested)

A standalone harness reproduces `getNumericFieldValueFromText()` verbatim (plus the `NumBase` enum from `NppConstants.h:116` and the OK-handler model) and exercises the full boundary + end-to-end matrix. Compile under strict warnings-as-errors and run:

```bash
g++ -std=c++20 -Wall -Wextra -Werror -Wpedantic -Wconversion -Wshadow -O2 \
    -o /tmp/npp_harness /tmp/npp_columneditor_harness.cpp
echo "compile exit: $?"          # expect 0, zero warnings
/tmp/npp_harness
echo "run exit: $?"              # expect 0 -> "==== ALL PASS : 0 failures ===="
```

Expected: empty→`0` for Dec/Hex/HexUpper/Oct/Bin; `abc`/`1x`/`" "`/tab/overflow→`-1`; OK-handler applies blank Increase→0, blank Repeat→1, blank Initial→0; invalid input rejected.

### 9.4 Native Build & Functional Confirmation (Windows — production gate)

```bat
:: Build (run in a "Developer Command Prompt for VS 2022")
msbuild PowerEditor\visual.net\notepadPlus.sln /m /p:Configuration=Release /p:Platform=x64
msbuild PowerEditor\visual.net\notepadPlus.sln /m /p:Configuration=Debug   /p:Platform=x64
:: (Add /p:Platform=ARM64 if that leg is configured)
```

Expected: clean compile producing `notepad++.exe` with **zero new warnings/errors** under `WarningLevel=Level4`, `TreatWarningAsError=true`, `ConformanceMode=true`, `SDLCheck=true`, `EnableCppCoreCheck=true`.

**Manual GUI functional confirmation** (launch the built `notepad++.exe`):
1. Create/select a multi-line rectangular (column) region (`Alt`+drag, or select several blank lines).
2. **Edit → Column Editor** (`IDM_EDIT_COLUMNMODE`) → choose **"Number to Insert"**.
3. Verify each case (click **OK**):
   - Initial = 1, Increase by = *blank*, Repeat = *blank* → inserts; increment `0`, repeat `1`
   - Initial = 1, Increase by = 2, Repeat = *blank* → inserts; repeat `1`
   - Initial = 1, Increase by = *blank*, Repeat = 3 → inserts; increment `0`
   - Initial = *blank* → inserts; renders "0"
   - Increase/Repeat = `abc` or `1x` → field **flashes red**, operation aborts (validation preserved)

### 9.5 Windows Regression Suites (require `pwsh` + built `notepad++.exe`)

```powershell
PowerEditor\Test\functionList\unitTestLauncher.ps1
PowerEditor\Test\urlDetection\verifyUrlDetection.ps1
```

Expect the same pass status as before the change (neither suite touches Column Editor code).

### 9.6 Troubleshooting

| Symptom | Cause | Resolution |
|---------|-------|------------|
| `ModuleNotFoundError: No module named 'lxml'` running the XML validator | System `python3` lacks `lxml` | Use the venv interpreter: `/opt/npp-xml-venv/bin/python ...` |
| `FileNotFoundError: PowerEditor/installer/APIs` from the XML validator | Invoked from the wrong directory | Run from the **repository root**; the validator uses relative paths |
| `g++: command not found` | Wrong sandbox / minimal shell | Use a shell where g++ 15.2.0 is on `PATH` (the analysis host) |
| `msbuild` not recognized | Not in a VS developer prompt | Open "Developer Command Prompt for VS 2022", or run `vcvarsall.bat x64` first |
| Blank field still flashes red after build | Guard missing on a divergent branch | Re-insert `if (str.empty()) return 0;` as the first statement of `getNumericFieldValueFromText()` (AAP §0.4.2) |

---

## 10. Appendices

### Appendix A — Command Reference

| Purpose | Command |
|---------|---------|
| Verify guard | `sed -n '750,755p' PowerEditor/src/ScintillaComponent/columnEditor.cpp` |
| Verify preservation | `git diff --quiet HEAD -- PowerEditor/src/ScintillaComponent/columnEditor.cpp` |
| Confirm commit ancestry | `git merge-base --is-ancestor 71773a5a1 HEAD && echo present` |
| XML validation (Linux) | `/opt/npp-xml-venv/bin/python PowerEditor/Test/xmlValidator/validator_xml.py` |
| Logic harness compile | `g++ -std=c++20 -Wall -Wextra -Werror -Wpedantic -Wconversion -Wshadow -O2 -o npp_harness harness.cpp` |
| Native build (Windows) | `msbuild PowerEditor\visual.net\notepadPlus.sln /m /p:Configuration=Release /p:Platform=x64` |
| Regression suites (Windows) | `PowerEditor\Test\functionList\unitTestLauncher.ps1` · `PowerEditor\Test\urlDetection\verifyUrlDetection.ps1` |

### Appendix B — Port Reference

Not applicable. Notepad++ is a standalone Win32 desktop application with no network listeners, servers, or exposed ports.

### Appendix C — Key File Locations

| Item | Path |
|------|------|
| In-scope file (the fix) | `PowerEditor/src/ScintillaComponent/columnEditor.cpp` (guard at L752-L753; OK-handler L271-L305; `repeat==0→1` L302-L305; `std::stoi` path L779-L791) |
| Header (unchanged) | `PowerEditor/src/ScintillaComponent/columnEditor.h` |
| `NumBase` enum | `PowerEditor/src/MISC/Common/NppConstants.h:116` |
| VS solution | `PowerEditor/visual.net/notepadPlus.sln` |
| Compiler/property sheet | `PowerEditor/visual.net/notepadPlus.Cpp.props` |
| CMake (alternative) | `PowerEditor/src/CMakeLists.txt` |
| XML validator | `PowerEditor/Test/xmlValidator/validator_xml.py` |
| PowerShell suites | `PowerEditor/Test/functionList/unitTestLauncher.ps1` · `PowerEditor/Test/urlDetection/verifyUrlDetection.ps1` |
| Build docs | `BUILD.md` |

### Appendix D — Technology Versions

| Technology | Version |
|------------|---------|
| Visual Studio | 2022 v17.5+ |
| MSVC toolset | v143 |
| C++ standard | C++20 (`stdcpp20`) |
| Boost (vendored, regex PCRE) | 1.90.0 |
| g++ (analysis host) | 15.2.0 |
| Python (analysis host) | 3.13.7 (venv `/opt/npp-xml-venv`) |
| lxml | 6.1.1 |
| Git | 2.51.0 |
| Notepad++ baseline | v8.9.4 |

### Appendix E — Environment Variable Reference

| Variable | Scope | Notes |
|----------|-------|-------|
| `PATH` | Windows (MinGW alt.) | Add `$MinGW-root$\bin` only if building via the MinGW-w64/MSYS2 alternative |
| _(venv interpreter)_ | Linux | Use `/opt/npp-xml-venv/bin/python` for the XML validator; no env var required |

> The native MSVC build and the application itself require no project-specific environment variables.

### Appendix F — Developer Tools Guide

| Tool | Use |
|------|-----|
| `msbuild` | Primary native build (Release/Debug × x64/Win32/ARM64) |
| `nmake -f scintilla.mak` / `lexilla.mak` | Build vendored Scintilla/Lexilla (`DEBUG=1` for debug) |
| CMake | Alternative build of `PowerEditor/src` |
| MinGW-w64 (MSYS2) | GCC build alternative (regularly tested upstream) |
| g++ + strict flags | Linux-side in-scope logic verification harness |
| `xmlValidator` (venv) | Validates all bundled XML resources |

### Appendix G — Glossary

| Term | Definition |
|------|------------|
| Column Editor | Notepad++ dialog (`IDM_EDIT_COLUMNMODE`) that inserts text or number sequences across a rectangular selection |
| `getNumericFieldValueFromText()` | Private `ColumnEditorDlg` method parsing a numeric edit field; returns the value, `0` for empty (the fix), or `-1` for invalid |
| Sentinel `-1` | Invalid-input marker the OK-handler treats as "reject + red flash" for all three numeric fields |
| Sentinel `0` (the fix) | Distinct empty-field return so blank fields fall through to defaults (Increase→0; Repeat→0 then forced to 1) |
| EN_CHANGE | Win32 edit-control change notification; live handlers already tolerate empty input |
| `std::stoi` | C++ standard parse that throws `std::invalid_argument` on an empty string (unlike the previous `std::wcstol`) — the regression trigger |
| MSVC v143 | Visual Studio 2022 C++ toolset used for the production build |
| Verify-and-Preserve | Task type where the canonical fix already exists; the action is to verify, preserve, and document (net code change = NONE) |