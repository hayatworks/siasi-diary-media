# Siasi Diary media

Public files for Siasi Diary's social media posts (siasidiary.pk). Windsor.ai, YouTube, Facebook, TikTok and X download videos from the `raw.githubusercontent.com` links of this repository, so it must stay public.

## Layout
- `videos/YYYY-MM-DD/` — the day's finished videos from the "SD Daily videos" agent: `report-1.mp4`, `report-2.mp4`, `report-1-reel-1.mp4` … `report-2-reel-3.mp4`, and thumbnails `report-1-thumb.jpg`, `report-2-thumb.jpg`.
  Link: `https://raw.githubusercontent.com/hayatworks/siasi-diary-media/main/videos/YYYY-MM-DD/<file>`
- `brand/` — logo bug (`logo-bug-256.png`) and wordmarks (`wordmark-en-on-dark.png`, `wordmark-ur-on-dark.png`) for overlays and end cards.

## Rules
- Only finished, published videos and their thumbnails. No raw footage, no voice files, no scripts with private notes.
- Each file under 95 MB (H.264, CRF 23, `-preset veryfast`); GitHub refuses files over 100 MB.
- Urdu font for overlays: load it from the site, https://siasidiary.pk/fonts/urdu/jameel-noori-nastaleeq-v4.woff2 (not stored here).
- Templates for scenes, reels and the final mix: https://github.com/hayatworks/pakistan-diary-media (`pipeline/`), recoloured for Siasi Diary (green #0E5A36, red #D7262E).
- Videos older than 30 days can be deleted to keep the repository small.
