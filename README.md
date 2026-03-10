[README.md](https://github.com/user-attachments/files/25875311/README.md)
# 📓 Field Notes & Curiosity Cabinet

A personal portfolio site built as an interactive field notebook — aged paper texture, pixel art lab, handwritten annotations, and a collection of curiosities.

---

## 🗺️ Sections

### Hero — FAN'S LAB
A pixel art room you can poke around in. Several things are clickable:

| Element | Interaction |
|---|---|
| **Character** (at the desk) | Click to hear what's on their mind |
| **3D Printer** | Click to start a print job — watch the progress bar |
| **Filament Spools** | Click to swap filament colour |
| **Sword** (on the wall) | Click to toggle the knight |
| **Headphones** | Click for a music moment |
| **Joystick** | Drag it around |

---

### A — Curiosity Cabinet
A horizontal scroll of collector's cards. Use the **◀ ▶** arrows or drag to browse.

Click any card to open a full **Record Card** with details, notes, and related content. Cards include: fossil, LEGO, dream car, 3D printing, camera, journal, guitar, minerals, watch, butterfly, electronics, and more.

---

### Brew Bar
An interactive pixel-art bar. Click the dispensers to pour a drink and watch the glass fill up. Click the **espresso machine** on the right to pull a shot.

---

### B — Life Timeline: 1995–
A zoomable personal timeline.

| Control | Action |
|---|---|
| **− / + buttons** or **slider** | Zoom in and out |
| **Drag** the timeline | Scroll through years |
| **Click a node** | Open the memory detail sheet |
| **＋ Add Memory** | Add a new life event |
| **✏ Edit / ✕ Delete** | Edit or remove any memory from the detail sheet |
| **💾 Export** | Download all memories as a JSON backup |
| **📂 Import** | Restore memories from a JSON file |

#### ⏱ BTTF Time Machine
Sits inside the timeline section. Set a destination year in the red **DESTINATION TIME** row:
- **Scroll wheel** over any field to nudge the value up/down
- **Type directly** into the red fields
- Click **AM/PM** to toggle
- Hold down **GAS** — the speedometer climbs to 88 mph, then the timeline auto-scrolls to your destination year and saves your last departure

---

### C — World Atlas
A hand-drawn style world map with travel pins. Click any pin to open a trip card with photos, notes, and dates. Use the filter controls to browse by region or mood.

---

### D — Projects & Collections
A pinboard of project cards. Click any card to expand it with full details, images, and write-ups.

---

## 💾 Data Persistence
Timeline memories and the last BTTF departure are saved to **localStorage** — they persist between sessions in the same browser.

Export your timeline via **💾 Export** before switching devices or browsers.

---

## 🛠 Tech
Single self-contained HTML file — no frameworks, no build step, no dependencies. Drop `index.html` anywhere and it works.
