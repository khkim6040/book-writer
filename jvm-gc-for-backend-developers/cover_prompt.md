# Cover Design Record

## Book Info
- Title: GC 로그부터 읽자 — 백엔드 개발자를 위한 JVM GC 실전 가이드
- Author: khkim6040
- Topic: JVM Garbage Collection — GC log analysis, incident debugging, tuning
- Audience: Backend developers with 3–5 years of experience

## Concept Options Considered

### Concept A — Terminal/Log Flow (SELECTED)
Dark navy background (#0a0e1a → #0d1b2a gradient) with faint grid lines.
GC log text streams in the mid-section at low opacity to create a "live terminal" texture.
Heap bar visualization (Eden / Survivor / Old / Free) as a color-coded row.
Bold white Korean title at large pointsize with cyan subtitle.
Vertical green accent bar on the left edge.

### Concept B — Memory Heatmap
Color-coded heatmap grid representing heap region states (G1 region colors).
More visual but risks looking decorative rather than authoritative.

### Concept C — Minimalist Typography
Pure dark background, oversized title, single accent color line.
Cleaner but less distinctive for a technical audience.

## Final Design Parameters
- Size: 1600x2560 (EPUB standard)
- Background: gradient #0a0e1a → #0d1b2a
- Accent color: #00ff8c (green) for primary elements
- Secondary color: #00dcff (cyan) for subtitle and secondary text
- Alert color: rgba(255,80,80,0.55) for OOM error line (adds authenticity)
- Title font: Helvetica (system), 110pt white
- Subtitle font: Helvetica, 44pt cyan
- Code/log font: Menlo (system monospace), various sizes

## Tool
ImageMagick 7.1.2-19 (magick command)

## Regeneration Notes
- To regenerate with a different accent color: change #00ff8c and #00dcff values
- To swap concepts: use Concept C for a cleaner look — remove log text layer and bars
- Log text opacity can be raised (0.10 → 0.20) to make the terminal feel stronger
- Korean text rendering depends on Helvetica.ttc system font on macOS
