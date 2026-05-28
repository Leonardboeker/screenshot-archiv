<div align="center">

![Screenshot Archiv banner](./banner.png)

# 📸 Screenshot Archiv

**Turn 3,000 iPhone screenshots into a searchable, categorized, deduplicated local web app — fully Claude-powered, ~3-6 hours of background runtime, no cloud upload.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Claude](https://img.shields.io/badge/Powered_by-Claude-D97757?logo=anthropic&logoColor=white)](https://claude.ai/code)
[![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)
[![Output: HTML](https://img.shields.io/badge/Output-Single--file_HTML-E34F26?logo=html5&logoColor=white)](#step-5--build-the-web-app)

</div>

You've got thousands of iPhone screenshots taking up space — film recommendations, restaurants you wanted to try, song snippets from a friend's playlist, books from a podcast, place pins from an Insta story. Searching through them in Photos is hopeless. This repo is the recipe for turning the whole pile into a clean single-page web app with search, genre filters, checklists ("watched", "heard", "bought"), per-entry deep links (IMDb, Spotify, Google Maps, Goodreads, Amazon), and a stats modal with category breakdowns.

The pipeline is **prompt + scripts, not an installable tool.** All the code lives in this README as PowerShell snippets you copy-paste. The heavy lifting is done by Claude Code agents running in parallel batches — categorize 20 images at a time, write a flat per-batch result file, compile + dedupe into one JSON, embed into a self-contained `index.html`.

> **Why no installable CLI?** Because the whole point is the agents do the analysis, and the only "code" needed is plumbing. This README is the tool. Fork it, point the paths at your screenshots folder, follow the five steps. Done.

---

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Folder structure](#folder-structure)
- [Step 1 — Generate the master file list](#step-1--generate-the-master-file-list)
- [Step 2 — Split into 20-image micro-batches](#step-2--split-into-20-image-micro-batches)
- [Step 3 — Launch agents in parallel](#step-3--launch-agents-in-parallel)
- [Step 4 — Compile raw results into `data.json`](#step-4--compile-raw-results-into-datajson)
- [Step 5 — Build the web app](#step-5--build-the-web-app)
- [Output categories & links](#output-categories--links)
- [Web app features](#web-app-features)
- [Key technical notes](#key-technical-notes)
- [Results from a real run](#results-from-a-real-run)
- [Reproducing this for your own screenshots](#reproducing-this-for-your-own-screenshots)
- [License](#license)

---

## What it does

1. Reads every screenshot from an iCloud Photos folder
2. Analyzes each image with Claude's vision API (via Claude Code agents)
3. Categorizes entries into: Films, Series, Music, Places, Events, Books, Products, Miscellaneous
4. Deduplicates and outputs a single-file HTML web app with:
   - Search across all fields
   - Genre filter chips (keyword-based, per category)
   - Country/City filter for Places
   - Checklist per entry (watched / heard / bought) — persisted in localStorage
   - Statistics modal with pie charts
   - Direct links to IMDb, Spotify, Google Maps, Goodreads, Amazon per entry

---

## Requirements

- **Claude Code** (claude.ai/code) with an active session
- **PowerShell** (Windows) — for batch file generation and compile scripts
- **iPhone screenshots** in a local folder (tested with iCloud Photos on Windows)
- ~3–6 hours of agent runtime for 3000+ images (runs fully in background)

---

## Folder structure

```
screenshots/
├── iCloud Fotos/          # source images (.PNG, .JPEG, .jpg)
│   └── lists/             # output folder
│       ├── temp_micro_0.md … temp_micro_N.md   # per-batch raw results
│       ├── data.json      # compiled, deduplicated dataset
│       ├── index.html     # the web app (self-contained, ~300KB)
│       └── _part1.html / _part2.html / build_html.ps1  # build scripts
├── all_files.txt          # master list of all image filenames
└── micro_0.txt … micro_N.txt   # 20-image batch input files
```

---

## Step 1 — Generate the master file list

Run this PowerShell from the screenshots folder to list all images:

```powershell
Get-ChildItem ".\iCloud Fotos" -File -Include "*.PNG","*.JPEG","*.jpg" `
  | Select-Object -ExpandProperty Name `
  | Set-Content "all_files.txt" -Encoding UTF8
```

---

## Step 2 — Split into 20-image micro-batches

**Important:** iPhone screenshots are 1179×2556 px — Claude's image API has a ~2000 px limit per dimension. Use batches of **maximum 20 images** per agent call.

```powershell
$files = Get-Content "all_files.txt"
$batchSize = 20
$batchIndex = 0
for ($i = 0; $i -lt $files.Count; $i += $batchSize) {
    $batch = $files[$i..([Math]::Min($i + $batchSize - 1, $files.Count - 1))]
    $batch | Set-Content "micro_${batchIndex}.txt" -Encoding UTF8
    $batchIndex++
}
Write-Host "Created $batchIndex batch files"
```

---

## Step 3 — Launch agents in parallel

In Claude Code, launch background agents for each batch. Use this exact prompt template — the restriction header is critical to prevent agents from using computer-use tools:

```
⚠️ STRICT RESTRICTION: Use ONLY Read and Write tools. Do NOT use computer-use, screenshots, or desktop control. Skip unreadable files silently.

Analyze iPhone screenshots. Working dir: `PATH_TO_SCREENSHOTS\iCloud Fotos`

Output format (pipe-separated, one entry per line):
FILM|Title|Year|filename
SERIE|Title|Season/Episode|filename
MUSIK|Artist|Title|filename
ORT|Name|Country|filename
EVENT|Name|Date|filename
BUCH|Title|Author|filename
PRODUKT|Name|Brand|filename
SONSTIG|Description|filename

SKIP: personal chats, lock screens, alarm clocks, system UI, anything personal/private.

Steps:
1. Read `PATH_TO_SCREENSHOTS\micro_N.txt` to get list of filenames
2. Read and analyze each image from `PATH_TO_SCREENSHOTS\iCloud Fotos\` using just the filename
3. Write all results to `PATH_TO_SCREENSHOTS\iCloud Fotos\lists\temp_micro_N.md`
```

Replace `PATH_TO_SCREENSHOTS` and `N` for each batch. For 160 batches, launch them in groups of ~30 simultaneously via the Claude Code Agent tool.

**Check which batches are missing:**

```powershell
$files = Get-ChildItem ".\iCloud Fotos\lists\temp_micro_*.md" |
  ForEach-Object { [int]($_.Name -replace 'temp_micro_(\d+)\.md','$1') } | Sort-Object
$missing = 0..159 | Where-Object { $_ -notin $files }
"Missing: $($missing -join ', ')"
```

---

## Step 4 — Compile raw results into `data.json`

```powershell
$listsDir = ".\iCloud Fotos\lists"
$entries = [System.Collections.Generic.List[object]]::new()
$seen    = [System.Collections.Generic.HashSet[string]]::new()

$batchFiles = Get-ChildItem "$listsDir\temp_micro_*.md" |
  Sort-Object { [int]($_.Name -replace 'temp_micro_(\d+)\.md','$1') }

foreach ($file in $batchFiles) {
    foreach ($line in (Get-Content $file.FullName -Encoding UTF8)) {
        if ($line -notmatch '^(FILM|SERIE|MUSIK|ORT|EVENT|BUCH|PRODUKT|SONSTIG)\|') { continue }
        $parts  = $line -split '\|'
        $cat    = $parts[0].Trim()
        $fields = @(); for ($i=1;$i -lt $parts.Count;$i++) { $fields += $parts[$i].Trim() }

        # Extract filename (last field matching image extension)
        $filename = ""
        for ($i=$fields.Count-1;$i -ge 0;$i--) {
            if ($fields[$i] -match '\.(PNG|JPEG|JPG|jpg|png|jpeg)$') {
                $filename=$fields[$i]; $fields=$fields[0..($i-1)]; break
            }
        }
        $f1    = if ($fields.Count -gt 0) { $fields[0] } else { "" }
        $f2    = if ($fields.Count -gt 1) { $fields[1] } else { "" }
        $notes = if ($fields.Count -gt 2) { ($fields[2..($fields.Count-1)] | Where-Object { $_ -ne "" }) -join " | " } else { "" }

        # Deduplicate
        $key = "$cat|$($f1.ToLower())|$($f2.ToLower())"
        if ($seen.Contains($key)) { continue }
        [void]$seen.Add($key)

        $entries.Add([PSCustomObject]@{ cat=$cat; f1=$f1; f2=$f2; notes=$notes; filename=$filename })
    }
}

($entries | ConvertTo-Json -Depth 3 -Compress) | Set-Content "$listsDir\data.json" -Encoding UTF8
Write-Host "Entries: $($entries.Count)"
```

---

## Step 5 — Build the web app

The web app is built from two static HTML template files (`_part1.html`, `_part2.html`) with the JSON data embedded between them. This avoids CORS issues with local `file://` loading.

```powershell
$listsDir = ".\iCloud Fotos\lists"
$data  = (Get-Content "$listsDir\data.json" -Encoding UTF8 -Raw) -replace '</', '<\/'
$html  = (Get-Content "$listsDir\_part1.html" -Encoding UTF8 -Raw) + $data +
         (Get-Content "$listsDir\_part2.html" -Encoding UTF8 -Raw)
$html | Set-Content "$listsDir\index.html" -Encoding UTF8
```

Open `index.html` directly in any browser — no server needed.

---

## Output categories & links

| Category | Fields | Auto-link |
|---|---|---|
| FILM | Title, Year | IMDb, Google |
| SERIE | Title, Info | IMDb, Google |
| MUSIK | Title, Artist | Spotify, YouTube |
| ORT | Name, Country | Google Maps, Google |
| EVENT | Name, Date | Google |
| BUCH | Title, Author | Goodreads, Amazon |
| PRODUKT | Name, Brand | Amazon, Google |
| SONSTIG | Description, Info | Google |

---

## Web app features

- **Search** — full-text across all fields
- **Genre chips** — keyword-based auto-tagging per category (e.g. Hip-Hop/Rap, Electronic, Horror, Action, Dokumentation, Kleidung, Elektronik, …)
- **Country / City filter** — appears when viewing Places; city list updates based on selected country
- **Checklist** — checkbox per entry, stored in `localStorage`; filter by Alle / Noch nicht / Erledigt
- **Statistics modal** — 6 donut charts: category distribution, completed items, music genres, film genres, product types, place types
- **Sortable columns** — click any column header

---

## Key technical notes

These cost time the first time around. Skim them once.

- **20 images per agent — hard limit.** iPhone screenshots are 1179×2556 px; Claude's image API has a ~2000 px per-dimension limit. Trying 25+ silently truncates results.
- **Restrict agents to Read/Write only.** Always include the `⚠️ STRICT RESTRICTION` header in the prompt — otherwise agents may attempt computer-use tools and cause chaos. Cost a full re-run the first time.
- **PowerShell here-strings: use `@'...'@` (single-quoted) for HTML/JS templates.** Double-quoted here-strings expand JS backticks and `${}` as PowerShell variables and silently break the embedded JavaScript. Single-quoted is literal.
- **Escape `</` in embedded JSON.** Replace `</` with `<\/` before injecting into the HTML, or any field containing `</` will prematurely close the inline `<script>` tag.
- **iCloud Fotos path on Windows.** PowerShell `Get-ChildItem` sometimes can't see iCloud folder contents (Windows On-Demand-File quirk). Workaround: use Claude's `Read` / `Glob` tools instead — they reliably access the files.

---

## Results from a real run

3,189 screenshots processed in one go:

| Category | Unique entries |
|---|---|
| Films | 98 |
| Series | 40 |
| Music | 288 |
| Places | 170 |
| Events | 85 |
| Books | 29 |
| Products | 356 |
| Miscellaneous | 1,036 |
| **Total** | **2,102** |

135 duplicates removed from 2,237 raw entries.

---

## Reproducing this for your own screenshots

1. Point `all_files.txt` generation at your own screenshots folder
2. Adjust batch count based on your image count (`total_images / 20`, rounded up)
3. Update all paths in the agent prompt template
4. Run Steps 2–5 above

The `_part1.html` and `_part2.html` templates (genre rules, JS logic, CSS) can be reused as-is — only `data.json` changes per user.

---

## License

[MIT](./LICENSE) — fork it, point it at your own screenshots, change the category names to whatever you actually photograph. Drop a note in an issue if you build a meaningfully different variant.

---

*Built with [Claude Code](https://claude.com/claude-code) · May 2026*
