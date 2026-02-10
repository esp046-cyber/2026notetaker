# 2026notetaker
Notes 2026 app — a single downloadable HTML file. Here's what's packed in:
Core Features
✍️ Auto-save as you type — saves 600ms after you stop, with a "Saved" pill indicator
🃏 Note cards with timestamp, first-line preview, and tag badges
🔍 Live search with yellow highlight on matched text
🏷️ 5 color-coded tags — Work (blue), Personal (pink), Ideas (purple), To-Do (green), Journal (amber) — filterable from the top row
📤 Export all notes as .txt file (top-right icon) or export/copy individual notes via the ⋮ menu
📌 Pin notes to keep them at the top
Design
Apple Notes–inspired minimalism with a warm #F7F6F2 parchment background
DM Serif Display for titles, DM Sans for body — elegant 2026 typography
1% margins throughout, compact card layout
Full mobile-first layout (max 430px, works on any screen)
Seeded with 4 example notes so it feels alive on first launch

HTML-only upgrades (actually buildable right now)
Rich text editor — bold, italic, bullet lists, inline code using contenteditable + execCommand or a micro library like Trix
Checklist mode — tap to check off items, stored as structured data
Image attachments — paste or pick an image, stored as base64 in localStorage
Note folders / notebooks — group notes beyond tags
Lock a note — password-protect sensitive notes with Web Crypto API
Full-text history — keep last 5 versions of each note, with restore
Markdown preview toggle — write in markdown, flip to rendered view
Share sheet integration — navigator.share() to send a note via OS share menu
Install as PWA — add a manifest.json + service worker so it installs to home screen and works offline like a real app
Drag to reorder — manual note ordering with touch drag
Note templates — start from "Daily Log", "Meeting Notes", "Idea Dump" starters
Statistics page — total words written, notes per tag, streak of days with notes

🟢 Quick polish upgrades
Haptic feedback on mobile (navigator.vibrate()) on delete/save
Pull-to-refresh gesture on the list
Larger tap targets and better accessibility (aria labels, focus rings)
Smooth page transitions (slide in/out between list and editor)
